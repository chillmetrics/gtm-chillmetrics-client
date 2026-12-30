# Chillmetrics Analytics for Google Tag Manager (server client)

This client receives the events of the [Chillmetrics web tag](https://github.com/chillmetrics/gtm-chillmetrics-tag) in your Google Tag Manager server container. It works with the [Chillmetrics server tag](https://github.com/chillmetrics/gtm-chillmetrics-server-tag), which sends them to [Chillmetrics](https://chillmetrics.co/en), the analytics solution by the Chillmetrics tracking and data agency.

## Install
**From Chillmetrics**, in Tracking: this client, the trigger and the server tag are created together, once you approve the changes.

**By hand**:
1. Download `template.tpl` from this repository.
2. In your server container: **Templates** > **Client Templates** > **New** > **More actions** > **Import**, choose the file, then save.
3. **Clients** > **New** > **Chillmetrics**. Name it **Chillmetrics** and save. It has no setting.
4. Add the [server tag](https://github.com/chillmetrics/gtm-chillmetrics-server-tag).

## What it does
- Claims only the Chillmetrics requests (`POST /v/e`). Every other request is left to your other clients.
- Does not read the visitor's IP address.
- Uses its own event names (`chillmetrics.*`), so your other tags do not fire by mistake.
- Accepts 20 events and 32 KB per request at most.

## The Chillmetrics templates
- [Web tag](https://github.com/chillmetrics/gtm-chillmetrics-tag)
- [Server client](https://github.com/chillmetrics/gtm-chillmetrics-client) (this one)
- [Server tag](https://github.com/chillmetrics/gtm-chillmetrics-server-tag)

## About Chillmetrics
[Chillmetrics](https://chillmetrics.co/en) is a tracking, data and analytics agency based in Lille, France. We build reliable data collection, then turn it into dashboards, audiences and conversions. Chillmetrics is also our own analytics solution: traffic, conversions and attribution, on the web and from your server.

- [Tracking installation](https://chillmetrics.co/en/service/tracking-installation): web, app and server
- [Server-side tracking](https://chillmetrics.co/en/tracking-server-side)
- [Google Tag Manager](https://chillmetrics.co/en/service/tracking-installation/gtm-google-tag-manager)
- [Analytics audit](https://chillmetrics.co/en/service/analytics-audit) and [GDPR audit](https://chillmetrics.co/en/service/gdpr-audit)

Questions or a project? [Contact us on chillmetrics.co](https://chillmetrics.co/en).

## En français
Ce client reçoit les événements de Chillmetrics, solution d'analytics, dans votre conteneur serveur Google Tag Manager. Il fonctionne avec la balise serveur Chillmetrics.

[Chillmetrics](https://chillmetrics.co) est une agence tracking, data et analytics basée à Lille. Nous fiabilisons la collecte de vos données, puis nous les transformons en tableaux de bord, audiences et conversions. Chillmetrics est aussi notre solution d'analytics : trafic, conversions et attribution, sur le web et depuis votre serveur.

En savoir plus : [installation de tracking](https://chillmetrics.co/service/installation-tracking), [conteneur GTM et data layer](https://chillmetrics.co/service/installation-tracking/gtm-google-tag-manager), [audit analytics](https://chillmetrics.co/service/audit-analytics), [audit RGPD](https://chillmetrics.co/service/audit-rgpd).
