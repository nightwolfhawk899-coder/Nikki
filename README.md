"""
Base44 API client for Nikki

A small, safe wrapper around the Base44 "entities" API.

Features:
- Reads BASE44_APP_ID and BASE44_API_KEY from environment by default (no hardcoded secrets).
- Uses requests.Session with retries/backoff for transient errors and rate limits.
- Separates query params (params) and request body (json).
- Convenience helpers: get_entities/get_entity/create_entity/update_entity/delete_entity.
- Auction-specific helpers: get_auction_items, iter_all_auction_items, get_auction_item, create_auction_item, update_auction_item.
- Demo CLI that only runs when executed directly.
"""
from __future__ import annotations

import os
import logging
from typing import Any, Dict, List, Optional, Union

import requests
from requests.adapters import HTTPAdapter, Retry

log = logging.getLogger(__name__)
DEFAULT_TIMEOUT = 10
DEFAULT_RETRIES = 3


class Base44Client:
    def __init__(
        self,
        app_id: Optional[str] = None,
        api_key: Optional[str] = None,
        timeout: int = DEFAULT_TIMEOUT,
        max_retries: int = DEFAULT_RETRIES,
    ) -> None:
        """
        Create a Base44Client.

        - app_id: Base44 application id. If not provided, read BASE44_APP_ID from env.
        - api_key: API key. If not provided, read BASE44_API_KEY from env.
        - timeout: HTTP request timeout in seconds.
        - max_retries: retry attempts for transient failures (429, 5xx).
        """
        self.app_id = app_id or os.getenv("BASE44_APP_ID")
        self.api_key = api_key or os.getenv("BASE44_API_KEY")
        if not self.app_id:
            raise ValueError("app_id not provided and BASE44_APP_ID not set in environment.")
        if not self.api_key:
            raise ValueError("api_key not provided and BASE44_API_KEY not set in environment.")

        self.base_url = f"https://app.base44.com/api/apps/{self.app_id}/entities"
        self.headers = {"api_key": self.api_key, "Content-Type": "application/json"}
        self.timeout = timeout

        # Session with retry/backoff for transient errors and rate limiting
        self.session = requests.Session()
        retries = Retry(
            total=max_retries,
            backoff_factor=0.5,
            status_forcelist=(429, 500, 502, 503, 504),
            allowed_methods=frozenset(["GET", "POST", "PUT", "PATCH", "DELETE", "HEAD", "OPTIONS"]),
        )
        adapter = HTTPAdapter(max_retries=retries)
        self.session.mount("https://", adapter)
        self.session.mount("http://", adapter)

    def _build_url(self, entity: str, entity_id: Optional[str] = None) -> str:
        url = f"{self.base_url}/{entity}"
        if entity_id:
            url = f"{url}/{entity_id}"
        return url

    def request(
        self,
        entity: str,
        method: str = "GET",
        entity_id: Optional[str] = None,
        params: Optional[Dict[str, Any]] = None,
        json: Optional[Dict[str, Any]] = None,
    ) -> Union[Dict[str, Any], List[Any], str]:
        """
        Low-level request method.

        Use params for query parameters (GET) and json for request body (POST/PUT).
        """
        url = self._build_url(entity, entity_id)
        method = method.upper()
        log.debug("Request %s %s params=%s json=%s", method, url, params, json)

        if method == "GET":
            resp = self.session.get(url, headers=self.headers, params=params, timeout=self.timeout)
        else:
            resp = self.session.request(method, url, headers=self.headers, json=json, timeout=self.timeout)

        try:
            resp.raise_for_status()
        except requests.HTTPError as exc:
            log.error("HTTP %s error for %s: %s\nResponse body: %s", resp.status_code, url, exc, resp.text)
            raise

        content_type = resp.headers.get("Content-Type", "")
        if "application/json" in content_type.lower():
            return resp.json()
        return resp.text

    # Convenience helpers

    def get_entities(self, entity: str, filters: Optional[Dict[str, Any]] = None, page: Optional[int] = None, limit: Optional[int] = None):
        """
        Fetch entities, with optional page & limit added to filters.
        Returns list or whatever the API returns.
        """
        params = dict(filters or {})
        if page is not None:
            params["page"] = page
        if limit is not None:
            params["limit"] = limit
        return self.request(entity, method="GET", params=params)

    def get_entity(self, entity: str, entity_id: str):
        """Fetch a single entity by id."""
        return self.request(entity, method="GET", entity_id=entity_id)

    def create_entity(self, entity: str, payload: Dict[str, Any]):
        """Create (POST) a new entity."""
        return self.request(entity, method="POST", json=payload)

    def update_entity(self, entity: str, entity_id: str, payload: Dict[str, Any]):
        """Update (PUT) an entity by id."""
        return self.request(entity, method="PUT", entity_id=entity_id, json=payload)

    def delete_entity(self, entity: str, entity_id: str):
        """Delete an entity by id."""
        return self.request(entity, method="DELETE", entity_id=entity_id)

    # Auction-specific helpers

    def get_auction_items(self, filters: Optional[Dict[str, Any]] = None, page: int = 1, limit: int = 50):
        """Fetch a page of AuctionItem entities."""
        return self.get_entities("AuctionItem", filters=filters, page=page, limit=limit)

    def iter_all_auction_items(self, filters: Optional[Dict[str, Any]] = None, limit: int = 50):
        """
        Simple paginator using page/limit semantics. Yields auction items until a page returns fewer than `limit`.
        If the API uses token/next-link pagination, replace this with proper next-link handling.
        """
        page = 1
        while True:
            items = self.get_auction_items(filters=filters, page=page, limit=limit)
            # normalize common shapes if necessary
            if isinstance(items, dict):
                for key in ("data", "items", "results"):
                    if key in items and isinstance(items[key], list):
                        items = items[key]
                        break
            if not items:
                break
            for it in items:
                yield it
            if isinstance(items, list) and len(items) < limit:
                break
            page += 1

    def get_auction_item(self, item_id: str):
        """Fetch a single AuctionItem by ID."""
        return self.get_entity("AuctionItem", item_id)

    def create_auction_item(self, payload: Dict[str, Any]):
        """Create a new AuctionItem."""
        return self.create_entity("AuctionItem", payload)

    def update_auction_item(self, item_id: str, payload: Dict[str, Any]):
        """Update an AuctionItem (e.g., new bid, change status)."""
        return self.update_entity("AuctionItem", item_id, payload)


if __name__ == "__main__":
    # Demo usage: requires BASE44_APP_ID and BASE44_API_KEY to be set in the environment.
    import json
    import sys

    logging.basicConfig(level=logging.INFO)

    APP_ID = os.getenv("BASE44_APP_ID")
    API_KEY = os.getenv("BASE44_API_KEY")
    if not APP_ID or not API_KEY:
        print("Set BASE44_APP_ID and BASE44_API_KEY in your environment to run the demo.", file=sys.stderr)
        sys.exit(1)

    client = Base44Client(app_id=APP_ID, api_key=API_KEY)
    try:
        page = client.get_auction_items(page=1, limit=50)
        print("Auction items (page 1):", json.dumps(page, indent=2))
    except Exception as exc:
        print("Demo error:", exc, file=sys.stderr)
