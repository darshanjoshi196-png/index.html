# Civil Quantity Estimator

A lightweight, open-source web utility for quick on-site civil engineering material estimates.

## Features
- **Concrete Mix Material Estimator:** Calculates wet/dry volume, cement bags (50 kg), sand, and aggregate for standard mix grades (M10, M15, M20, M25).
- **Brickwork & Mortar Estimator:** Computes modular brick counts along with cement and sand requirements for common mortar ratios (1:4, 1:5, 1:6).
- Zero dependencies — runs directly in any browser.

## Usage
Open `index.html` in your web browser, enter the dimensions in meters, select the mix/mortar ratio, and click calculate.

## Assumptions
- Dry volume factor for concrete: `1.54`
- Dry volume factor for brickwork mortar: `1.33`
- Standard modular brick size: `190 × 90 × 90 mm` (`200 × 100 × 100 mm` with mortar)
- Volume of 1 cement bag (50 kg): `0.0347 m³`

## License
MIT License
