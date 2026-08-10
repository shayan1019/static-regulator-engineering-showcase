# Architecture and safety boundary

The tool follows a simple three-layer shape: a browser-based form UI, a Flask request handler, and a calculation engine that implements the actual regulator sizing rules (winding/tap, booster, busbar, ACB, SCR).

Keeping the calculation engine separate from the Flask/UI layer means the domain logic can be reasoned about and tested independently of how it's presented — the web layer's only job is collecting input and rendering the result.

For field/shop-floor use, the same Flask app is packaged into a single Windows executable via PyInstaller, so it can run on a machine without a Python environment installed.

The public case study intentionally does not document the exact calculation formulas, the factory-calibrated constant tables the private version uses, or any inventory/stock data. Those are private engineering and business data.
