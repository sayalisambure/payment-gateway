# Multi-Gateway Payment Processing System

A Java-based payment processing application that simulates multiple payment gateways using Object-Oriented Programming (OOP) principles and five software design patterns.

## Overview

This project implements a unified payment processing system that supports multiple payment gateway providers, including simulated Paytm and Razorpay gateways.

It follows a modular architecture that separates payment validation, initiation, confirmation, gateway selection, and payment processing logic.

## Features

- **Multiple Payment Gateways:** Supports simulated Paytm and Razorpay payment processing.
- **Payment Validation:** Validates transaction amounts and currency requirements.
- **Unified Payment Workflow:** Implements validation, initiation, and confirmation stages.
- **Retry Mechanism:** Automatically retries failed payments based on configurable retry limits.
- **Modular Architecture:** Separates gateway-specific logic from the main payment service.
- **Extensibility:** Allows additional payment gateway implementations through common interfaces.

## Technologies Used

- Java
- Object-Oriented Programming
- Java Interfaces and Abstract Classes
- Java Collections and Random Utilities

## Design Patterns Implemented

| Design Pattern | Implementation | Purpose |
|---|---|---|
| Strategy | BankingSystem | Encapsulates different payment processing strategies. |
| Factory | GatewayFactory | Creates appropriate payment gateway objects. |
| Singleton | PaymentService, PaymentController, GatewayFactory | Ensures a single shared instance of selected components. |
| Proxy | PaymentGatewayProxy | Adds retry functionality around payment processing. |
| Template Method | PaymentGateway | Defines a standard payment processing workflow. |

## System Architecture

```text
             Client
               |
               v
      PaymentController
               |
               v
        GatewayFactory
               |
               v
      PaymentGatewayProxy
               |
               v
        PaymentGateway
          /        \
         v          v
    PaytmGateway  RazorpayGateway
         |          |
         v          v
    PaytmBanking  RazorpayBanking
         \          /
          v        v
       Payment Processing
