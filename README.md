# Calendite for Home Assistant

A Home Assistant add-on repository with one add-on: **Calendite**, the server and link page for
putting your [Calendite](https://calendite.com) calendar to work in Home Assistant.

## Add this repository

[![Add repository to my Home Assistant](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2FCalendite%2Fhomeassistant-addon)

Or by hand: **Settings → Add-ons → Add-on Store → ⋮ → Repositories**, then paste
`https://github.com/Calendite/homeassistant-addon` and **Add**.

Then install **Calendite** from the store and open it from the sidebar to link your phone.

## What's in here, and what isn't yet

This repository only ships the add-on itself: the server and the link page. The richer side of
Calendite in Home Assistant — a device per person, entities for calendar items and Tags, the
branded sidebar icon, and automation triggers — comes from a separate Home Assistant integration
(`custom_components/calendite`) that is not distributed yet (no HACS repository yet), so it has to
be installed by hand for now. See `calendite/DOCS.md` in this repo for the exact, current gaps.

The add-on's image is built from Calendite's private source and published to
`ghcr.io/calendite/homeassistant-addon`; this repository holds only the add-on's manifest and
documentation, not the source.
