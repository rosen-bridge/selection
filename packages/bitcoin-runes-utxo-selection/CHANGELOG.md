# @rosen-bridge/bitcoin-runes-utxo-selection

## 2.2.0

### Minor Changes

- Support Node.js 24 and set `engines` to Node.js `^24.24.0` and npm `^11.21.3`

### Patch Changes

- Update dependencies
  - @rosen-bridge/abstract-box-selection@1.1.0
  - @rosen-bridge/selection-types@1.1.0

## 2.1.0

### Minor Changes

- Added an optional address field to the BitcoinRunesUtxo type.

## 2.0.3

### Patch Changes

- Update dependencies
  - @rosen-bridge/abstract-box-selection@1.0.2

## 2.0.2

### Patch Changes

- Remove dependency @rosen-bridge/abstract-logger@3.1.0

## 2.0.1

### Patch Changes

- Update dependencies and fix package-lock
- Sort imports
- Update dependencies
  - @rosen-bridge/abstract-box-selection@1.0.1
  - @rosen-bridge/selection-types@1.0.1

## 2.0.0

### Major Changes

- Update node version to 22.18

### Patch Changes

- Update dependencies
  - @rosen-bridge/abstract-logger@3.0.0
  - @rosen-bridge/abstract-box-selection@1.0.0
  - @rosen-bridge/selection-types@1.0.0

## 1.1.0

### Minor Changes

- Add `uncoveredAssets` field to `getCoveringBoxes` returning object when boxes cannot cover the required assets

### Patch Changes

- Update dependencies
  - @rosen-bridge/abstract-box-selection@0.4.0
  - @rosen-bridge/selection-types@0.2.0

## 1.0.3

### Patch Changes

- Re-export all types of `@rosen-bridge/abstract-box-selection` package
- Update dependencies
  - @rosen-bridge/abstract-box-selection@0.3.0

## 1.0.2

### Patch Changes

- Update dependencies
  - @rosen-bridge/abstract-box-selection@0.2.2

## 1.0.1

### Patch Changes

- Update dependencies
  - @rosen-bridge/abstract-box-selection@0.2.1

## 1.0.0

### Major Changes

- Remove `generateFeeEstimator` function

### Minor Changes

- Additional asset balance no longer contains the estimated fee and the object returns the fee as a separate property

### Patch Changes

- Update dependencies
  - @rosen-bridge/abstract-box-selection@0.2.0

## 0.1.1

### Patch Changes

- Fix build-time generated filenames
- Update dependencies
  - @rosen-bridge/abstract-box-selection@0.1.1
