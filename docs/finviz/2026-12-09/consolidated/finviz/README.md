# Comma-separated exports

All 12 consolidated groups have single-line, comma-separated exports without spaces. Original files remain unchanged.

US_Stocks_Finviz.txt: Stock Screener, 232 symbols. ETF_Finviz.txt: ETF Screener, 48 symbols. Remove .us and map BRK.B to BRK-B. Individual listings have not been comprehensively validated.

Files ending in _MT4_csv_unverified.txt retain original broker symbols, including .eu and .uk. They are NOT validated Finviz screener inputs. Foreign listings, FX, metals, energies, futures, indices and crypto require instrument-specific mapping or another Finviz section. Do not strip foreign suffixes blindly: ticker collisions may select unrelated US securities.

ForexZ is not included because source contents are unknown.
