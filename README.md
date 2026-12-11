# SolidPOS

**A Windows point of sale with local sales and web administration**  
Status: in development. This repository documents the product; it does not distribute the application or its source code.

## The operational problem

A cashier should be able to keep recording sales when the internet drops. Managers also need a separate view of the operation, without doing administration on the same screen used for checkout.

## How the product is organized

- **Windows register:** the desktop app is designed around point-of-sale workflows and local records. Its local database is SQLite.
- **Server API:** an ASP.NET Core service separates the register and the administrative interface from server-side data storage, which uses PostgreSQL.
- **Web dashboard:** the React and TypeScript interface is the starting point for reviewing and administering the operation away from the register.
- **POS Builder:** a guided configuration module is developed in the same product. It uses a preview and validation to help prepare a setup before deployment.

## Architecture at a glance

```mermaid
flowchart LR
    Register[Windows register] --- Local[(Local SQLite)]
    Register --> API[ASP.NET Core API]
    Panel[React admin dashboard] --> API
    API --- Server[(Server PostgreSQL)]
```

The diagram shows component responsibilities. It does not imply that every synchronization, platform or hardware scenario has been certified.

## Stack and verification

- **Desktop:** C#, .NET and WPF.
- **API and data:** ASP.NET Core, SQLite and PostgreSQL.
- **Dashboard:** React, TypeScript and Vite.
- **Checks that matter:** recording a sale with connectivity lost, reconnecting without duplicate records, checking totals, and printing with the actual peripherals planned for the installation. These are acceptance checks, not a claim of successful certification.

## Public scope

This is a product case study. The implementation, data, configuration, and customer materials are not included. No public installer, production certification or general hardware compatibility is claimed here. For an evaluation, [contact SolidBit](https://github.com/solidbitguccifer-afk#contacto).
