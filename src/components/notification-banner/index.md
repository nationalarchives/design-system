---
layout: collection-page.njk
title: Notification banner
description: Show important messages at the top of the page.
group: components
cardImage: /notification-banner.svg
phase: to-be-reviewed
statusTestedWithoutJavaScript: 1
statusTestedWithoutCSS: 1
statusPassedDacAudit: 2
statusAnalytics: 0
priority: 1
---

{% from "partials/example.njk" import example %}

{{ example({ title: "Notification banner example", group: "components", item: "notification-banner", example: "default", html: true, nunjucks: true, size: "m" }, 2) }}

## When to use this component

Use this component to display important messages at the top of the page that require the user's attention.

## When not to use this component

Do not use the notification banner for displaying error messages. Use the [error summary component](../error-summary/) instead.

Do not use the notification banner for showing the end state of a task. Use the [panel component](../panel/) instead.

## How it works

Place the notification banner at the top of the `<main>` element, above the page's `<h1>`.

Only use one notification banner per page.

## Levels

There are four levels of notification banners: default, low, medium and high.

The level only changes the colour of the banner to help indicate the severity of the message but in some systems, a higher level may also override a lower one.

## Dismissing a notification banner

If the notification banner has a unique ID and settings cookies have been accepted, it can be dismissed by the user.

A list of dismissed notification banners is stored in a cookie, by default named `dismissed_notifications`.

Once dismissed, it will not reappear for that user until the user's session expires.

{% if phase != "official" %}
## Component status
{% include "partials/component-status.njk" %}
{% endif %}
