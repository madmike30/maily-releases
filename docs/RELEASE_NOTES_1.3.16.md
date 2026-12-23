# Maily 1.3.16

Leave the model set to **Automatic (fast)** to follow lightweight text models as they become available. Maily uses model names and descriptions to identify lightweight options, then favors the lowest supported reasoning level. If none are recognized, it uses the catalog's speed hints and provider preference.

Maily measures ordinary requests without sending a second copy of a message. The first few requests can use different lightweight models. Once each eligible model has three successful samples, the lowest median response time wins. Short and long inputs are tracked separately. The last seven samples per model and size group are considered, subject to a shared 128-sample limit and one-hour expiry. Measurements stay in memory and reset on restart. Failed models are set aside for ten minutes when another candidate is available.

Manual selections remain fixed. If the catalog is unavailable, Automatic uses the runtime default and cannot guarantee a particular reasoning level.

- Automatic learns which lightweight model responds fastest from ordinary requests and uses the lowest supported reasoning setting. You can still pick a model yourself.
- Maily retries temporary startup failures. Open Settings to check the connection or copy a diagnostic report.
- Cancel slow requests and keep your latest edits when a delayed reply arrives.
