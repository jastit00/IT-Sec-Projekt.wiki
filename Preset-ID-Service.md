# Modul: Preset ID Service

Author: Michaja Hummel

## Introduction

### Motivation

This module is responsible for managing various dashboard presets via a preset ID. It implements User Story 4, in combination with the ChartVisibility service.


## Technical description

The module exposes an observable that allows subscribers to react to changes. It also provides getter and setter methods to retrieve or update the current preset ID.

## 


## Risks

1. It depends on RxJS: if not properly updated, it could lead to errors or unexpected behavior.
2. Inconsitant state: if multiple components or services update the preset ID at the same time a race condition may occur.
3. Memory Leak: if components or services are not properly unsubscribed from the preset Id observable.