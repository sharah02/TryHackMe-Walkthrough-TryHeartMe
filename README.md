# TryHeartMe — TryHackMe Challenge

A repository documenting my solution for the **TryHeartMe** web exploitation challenge from TryHackMe's **Love at First Breach 2026** event.

## Overview

* **Platform:** TryHackMe
* **Room:** TryHeartMe
* **Category:** Web Exploitation
* **Difficulty:** Easy
* **Event:** Love at First Breach 2026
* **Vulnerability Covered:** Insecure JWT Handling & Client-Side Claim Tampering

## About the Challenge

TryHeartMe is a Valentine's-themed web application challenge focused on identifying and exploiting improper JSON Web Token (JWT) validation and client-side session management to gain unauthorized privileges.

## Methodology

* **Environment & Target Review:** Set up the lab environment and reviewed the challenge objective.
* **Token Inspection:** Checked browser cookies (`tryheartme_jwt`) and decoded the JWT payload claims.
* **Claim Tampering:** Modified JWT claims client-side and replaced the session token.
* **Privilege Escalation & Flag Retrieval:** Refreshed the session to access restricted functionality, complete the purchase, and obtain the flag.

## Repository Contents

* `TryHeartMe_Walkthrough.pdf` Step-by-step documentation and screenshots detailing the vulnerability analysis and exploitation process.

## Disclaimer

This material is intended strictly for educational purposes and authorized security training within the TryHackMe lab environment.
