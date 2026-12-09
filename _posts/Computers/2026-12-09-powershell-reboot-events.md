---
layout: single
title: Getting Reboot Events with Powershell
categories: computer powershell sysadmin
permalink: /computers/powershell-reboot-events
author: Pugnacious
toc: true
toc_label: Table of Contents
excerpt: Using powershell to get system reboot events
---

## Introduction

I had occasion to check on a machine where the help desk team said that the end user claimed the machine updated and rebooted during active hours.  Normally, we limit reboot events on that specific category of machine to after business hours.  I checked the machine using the following command and it spit out a reboot timeline that didn't match the end user's story.  You be the judge on that one, I sent it back to the helpdesk for further scruitiny.  

You as the reader though, are here for information.  Here's the snippet.  Hope it helps someone out.

### Powershell

<code>
Get-WinEvent -FilterHashtable @{
    LogName = 'System'
    Id      = 1074, 6005, 6006, 6008, 41
} -MaxEvents 50 | Sort-Object TimeCreated |
    Format-Table TimeCreated, Id, ProviderName, Message -Wrap
</code>