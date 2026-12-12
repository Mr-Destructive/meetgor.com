---
type: projects
title: ShipMail
description: "An email client for freight forwarders that knows which shipment an email is about."
date: 2026-11-29
tags: ['typescript', 'cloudflare', 'email']
hash: b63af1d6fefe881d4d12aa70edc1bdb4d3e42849ffbe572c8f91020dc710d8b5
slug: shipmail
---
Freight people live in their inbox. Bookings, BLs, rate quotes, delay updates, all of it comes over mail, and the only way to connect a mail to a shipment is your memory.

ShipMail is a regular email client first. On top of that it pulls out shipment references, bookings, contacts and documents, and links each thread to the shipment it concerns. So you open a mail and see what changed and what needs a reply, not just what it says.

Not an ERP with an email tab bolted on. Email stays the workspace.

Built with Workers, Durable Objects for mailbox sync, Drizzle and a Vite frontend. Work in progress, not public yet.