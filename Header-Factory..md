Header factory component.

## Requirements:
Ability to add default headers.

Ability to inject headers.

Ability to add request-specific headers.

# Implementation.
Centralized header configuration

Type-safe header operations

Reusable configurations

Validation pipeline

Immutable cloning

Preset configurations

Per-request customization

The design follows the Open/Closed principle by allowing extension through:

Header presets

Custom validators

Subclassing

Configuration cloning

