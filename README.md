# Static Regulator Engineering Calculator (Sanitized Engineering Showcase)

> A private power-electronics engineering calculator presented as a public, architecture-first case study.

This project is a desktop engineering tool built from hands-on static voltage regulator production and repair experience — it automates a set of calculations that would otherwise be done manually during regulator sizing and configuration work.

## Engineering contribution

- **Domain coverage**: single-phase and three-phase static voltage regulator engineering, including winding/tap configuration, booster sizing, busbar sizing, ACB (air circuit breaker) selection, and SCR (thyristor) sizing.
- **Web-based calculator UI**: a lightweight Flask backend serving a browser-based input/output interface, so the tool runs locally without needing the underlying engineering logic to be re-derived by hand each time.
- **Desktop packaging**: the web interface is packaged as a standalone Windows executable (PyInstaller) so it can run on a shop-floor machine without a separate Python install.
- **Domain/software separation**: the calculation rules are kept as a distinct layer from the web/presentation code, so the engineering logic isn't tangled with UI concerns.

## Public boundary

This is a sanitized showcase, not the production tool. It deliberately excludes the actual calculation source code, the real factory-calibrated engineering constants/tables used in production, internal inventory and stock-tracking spreadsheets, and any device photos. What's documented here is the engineering scope and software structure, not the implementation or the underlying factory data.

**No certification claim is made or implied** — this is an internal engineering aid, not an IEC-certified or independently validated calculation authority.

## Architecture

```mermaid
flowchart LR
    UI[Browser UI] -->|form input| Flask[Flask backend]
    Flask --> Engine[Calculation engine]
    Engine -->|winding/tap, booster, busbar, ACB, SCR| Result[Sizing result]
    Flask --> Result
    Result --> UI
```

## Technology

Python, Flask, HTML/CSS/JS, PyInstaller.

## Visual overview

![Static Regulator Engineering Calculator](assets/static-regulator-hero.png)

![Static regulator schematic](assets/static-regulator-schematic.png)

## Demo

No screenshots are included yet — this section is reserved for a future UI screenshot using synthetic/illustrative input values, once one is captured and reviewed for anything factory-specific before publishing.

## License

MIT for the documentation in this repository. The private calculator implementation and its engineering constants are not licensed or included.
