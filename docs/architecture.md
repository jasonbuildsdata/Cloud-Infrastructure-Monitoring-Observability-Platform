# Architecture

## Overview

This project implements an end-to-end monitoring and observability pipeline for simulated APC UPS and environmental telemetry.

## Data Flow

Simulated APC device data → LibreNMS → InfluxDB → Grafana

## Components

| Component | Role |
|---|---|
| VMware Fusion | Hosts the Ubuntu virtual machines |
| Ubuntu 24.04 | Operating system for the monitoring environment |
| LibreNMS | Discovers and polls simulated APC devices through SNMP |
| InfluxDB | Stores exported time-series monitoring data |
| Grafana | Visualizes UPS and environmental telemetry |

## Virtual Machines

| VM | Services | Purpose |
|---|---|---|
| VM1 | LibreNMS and SNMP simulator | Collects simulated APC telemetry and exports it to InfluxDB |
| VM2 | InfluxDB and Grafana | Stores telemetry and provides dashboards |

## Current Scope

The current simulator data supports APC UPS monitoring. Planned dashboard coverage includes UPS health and status, temperature, humidity, and water-leak detection.
