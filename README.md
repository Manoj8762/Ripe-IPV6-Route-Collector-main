<<<<<<< HEAD
# RIPE IPv6 Route Collector

=======
# Ripe-IPV6-Route-Collector-main
RIPE IPv6 Route Collector
>>>>>>> fb881c857d68f94a4d485f7372ebf300e2e43719
A production-style IPv6 route collection and analytics system built around RIPE RIS routing data.

This project downloads BGP routing snapshots from RIPE RIS collectors, extracts IPv6 prefixes, validates and normalizes routes, stores them in a database, and provides analytics APIs for route visibility and anomaly detection.

The repository is designed to simulate realistic networking infrastructure workflows involving:
<<<<<<< HEAD
- BGP route collection
- IPv6 prefix processing
- async worker pipelines
- route normalization
- database-backed storage
- analytics processing
- API exposure

---
=======

- BGP route collection

- IPv6 prefix processing

- async worker pipelines

- route normalization

- database-backed storage

- analytics processing

- API exposure
>>>>>>> fb881c857d68f94a4d485f7372ebf300e2e43719

# Features

## Route Collection
<<<<<<< HEAD
- Downloads RIPE RIS RIB snapshots
- Supports multiple RRC collectors
- Handles retry and download validation
- Tracks processed snapshots

## IPv6 Prefix Parsing
- Extracts IPv6 prefixes from BGP dumps
- Validates IPv6 network formats
- Normalizes compressed prefixes

## Storage Layer
- SQLAlchemy database integration
- Route persistence
- Duplicate prevention
- Collector metadata tracking

## Async Worker Processing
- Concurrent route processing
- Queue-based ingestion pipeline
- Background processing support

## Analytics
- Route visibility calculations
- Route anomaly detection
- Route flapping analysis

## API
- FastAPI-based service
- Route retrieval endpoints
- Health/status endpoints

---
=======

- Downloads RIPE RIS RIB snapshots

- Supports multiple RRC collectors

- Handles retry and download validation

- Tracks processed snapshots

## IPv6 Prefix Parsing

- Extracts IPv6 prefixes from BGP dumps

- Validates IPv6 network formats

- Normalizes compressed prefixes

## Storage Layer

- SQLAlchemy database integration

- Route persistence

- Duplicate prevention

- Collector metadata tracking

## Async Worker Processing

- Concurrent route processing

- Queue-based ingestion pipeline

- Background processing support

## Analytics

- Route visibility calculations

- Route anomaly detection

- Route flapping analysis

## API

- FastAPI-based service

- Route retrieval endpoints

- Health/status endpoints

>>>>>>> fb881c857d68f94a4d485f7372ebf300e2e43719

# Project Structure

```text
<<<<<<< HEAD
Ripe-IPV6-Route-Collector/
│
├── collector/
├── parser/
├── storage/
├── analytics/
├── workers/
├── api/
├── tests/
├── data/
├── logs/
└── scripts/
=======
RIPE-IPv6-Route-Collector/
│
├── collector/       # RIPE RIS snapshot downloading
├── parser/          # IPv6 prefix extraction and validation
├── storage/         # Database models and persistence
├── analytics/       # Route visibility and anomaly detection
├── workers/         # Asynchronous processing pipeline
├── api/             # FastAPI application and endpoints
├── tests/           # Unit and integration tests
├── data/            # Downloaded and processed routing data
├── logs/            # Application and worker logs
├── scripts/         # Utility and execution scripts
│
└── README.md
>>>>>>> fb881c857d68f94a4d485f7372ebf300e2e43719
