# Localization as a Behavior-Preserving Refactoring

[Article index](../README.md)

Moving game text into language files is not only a translation task. If display strings are also used as identifiers or rule inputs, localization can accidentally alter gameplay.

## Establish a reference before moving text

Separate stable IDs, rule data, and presentation strings. Export a deterministic text snapshot from the existing application, including generated descriptions and formatted values. Compare it with the original-language output after each migration step.

Text equivalence does not prove behavior equivalence. Run representative deterministic gameplay scenarios with identical rules, seeds, and choices under both the original and a deliberately different test language. Compare decisions and outcomes, not the translated names.

## Translate sentences, not concatenated fragments

A complete sentence key with named or indexed parameters gives translators control of word order. Validate required parameters, missing keys, duplicate keys, and fallback behavior. Avoid assuming that adjectives, labels, and nouns can be concatenated in the same order for every language.

A compact card can use a short description and an optional glossary or detail view. The underlying mechanics should remain unchanged. Test that opening or dismissing a detail view cannot accidentally select the card.

## Check real layouts and font rights

Use representative captures for long labels, dense screens, dialogs, and dynamic values in each supported language. Check glyph coverage, line breaks, fallback fonts, and the license for redistribution. Confirm language selection and persistence through a real application restart.

Keep baseline failures and capture-process errors visible. A screenshot without visible clipping is not proof that touch interaction or every language works.

## Trace one locale from installation to a live switch

Pick a supported language whose script differs from the default. Can a player read its name in the language picker before selecting it? Leave a user-created item unnamed, change languages, and revisit the item through search, a detail page, and a ranking list. The generated fallback name should follow the interface language. A name typed by a player should survive the switch unchanged.

Check three artifacts independently. Inspect the language resources in the packaged application, the language declaration in the final merged manifest or application bundle, and the storefront listing for that exact release. A declaration in an intermediate module can disappear during packaging. A listing can change before a new binary reaches a device. Record which build was installed when checking first launch and the system language selector.

## Limits

Byte-for-byte comparison is appropriate for output intended to remain unchanged. It does not judge translation quality or naturalness. Human language review and target-device usability remain separate.

Related: [From AI-Generated UI Assets to Usable Unity Screens](ai-generated-ui-assets-in-unity.md).
