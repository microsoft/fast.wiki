# Localization
Localized across 194 countries and 15 regions. Each region includes different fonts character sets including fallbacks fonts for different browsers to ensure great readability for all users.

### Setting language and local
Documents should set the `dir` attribute on the document root. Additionally, if direction changes within the document, the `bdo` element should be used with the `dir` attribute.

```html
<html dir="rtl">.
    <bdo dir="ltr">
        <!-- Inner content -->
    </bdo>
</html>
```

Documents should set the `lang` attribute on the document root. Language codes should also be set within documents if that section of the document is in a different language than the root.

```html
<html lang="en-US">
    <section lang="ja-JP">
        <!-- Inner content -->
    </section>
</html>
```

### Including styles
Style sheets are built on Fluent Web using Webpack and optimized for each region. These compiled style sheets can then be included as a link reference in the `<head>` of the HTML document.

Each local is pre-processed for RTL (right to left) or LTR (left to right) HTML elements. For example, margin, padding, float, left, right, text-align, border-radius, background positions, box shadows and transformation rotated.

### Supported Regions
The following font character sets are available:
* Arabic
* Armenian
* Hebrew
* Chinese simplified
* Chinese traditional
* Cyrillic
* East European
* Georgian
* Greek
* Indian
* Japanese
* Korean
* Thai
* Vietnamese
* West European

#### Localization Mappings
Our mapping file is kept up-to-date and included in FW.Framework source code repository. 

```json
{
    "rtl": {
        "arabic": [
            "ar-ae",
            "ar-bh",
            "ar-dz",
            "ar-eg",
            "ar-gulf",
            "ar-jo",
            "ar-iq",
            "ar-kw",
            "ar-lb",
            "ar-ly",
            "ar-ma",
            "ar-mr",
            "ar-om",
            "ar-ps",
            "ar-qa",
            "ar-sa",
            "ar-so",
            "ar-td",
            "ar-tn",
            "ar-ye",
            "ku-arab-iq"
        ],
        "hebrew": [
            "he-il"
        ]
    },
    "ltr": {
        "chinese-simplified": [
            "zh-cn"
        ],
        "chinese-traditional": [
            "zh-hk",
            "zh-tw"
        ],
        "cyrillic": [
            "bg-bg",
            "kk-kz",
            "ru-by",
            "ru-kz",
            "ru-ru",
            "ru-tm",
            "uk-ua"
        ],
        "east-european": [
            "az-latn-az",
            "bs-ba",
            "cs-cz",
            "et-ee",
            "hr-ba",
            "hr-hr",
            "hu-hu",
            "lt-lt",
            "lv-lv",
            "pl-pl",
            "ro-md",
            "ro-ro",
            "sk-sk",
            "sl-si",
            "sr-latn-me",
            "sr-latn-rs",
            "tr-tr"
        ],
        "greek": [
            "el-gr"
        ],
        "indian": [
            "as-in",
            "bn-in",
            "gu-in",
            "hi-in",
            "kapp-ok-in",
            "kn-in",
            "kok-in",
            "ml-in",
            "mr-in",
            "or-in",
            "pa-in",
            "ta-in",
            "te-in"
        ],
        "japanese": [
            "ja-jp"
        ],
        "korean": [
            "ko-kr"
        ],
        "thai": [
            "th-th"
        ],
        "vietnamese": [
            "vi-vn"
        ],
        "west-european": [
            "da-dk",
            "de-at",
            "de-ch",
            "de-de",
            "de-li",
            "en-ai",
            "en-am",
            "en-au",
            "en-aw",
            "en-bb",
            "en-bd",
            "en-ca",
            "en-cy",
            "en-dm",
            "en-eg",
            "en-fk",
            "en-gb",
            "en-gd",
            "en-gh",
            "en-gulf",
            "en-gy",
            "en-hk",
            "en-ie",
            "en-in",
            "en-is",
            "en-jm",
            "en-jo",
            "en-ke",
            "en-kn",
            "en-kw",
            "en-lb",
            "en-lc",
            "en-lk",
            "en-lr",
            "en-ls",
            "en-mh",
            "en-ms",
            "en-mt",
            "en-mw",
            "en-my",
            "en-na",
            "en-nf",
            "en-ng",
            "en-nz",
            "en-pg",
            "en-ph",
            "en-pk",
            "en-pw",
            "en-sa",
            "en-sg",
            "en-sl",
            "en-sz",
            "en-tc",
            "en-to",
            "en-tt",
            "en-tz",
            "en-ug",
            "en-us",
            "en-vc",
            "en-vg",
            "en-vi",
            "en-ws",
            "en-za",
            "en-zm",
            "en-zw",
            "es-ar",
            "es-bo",
            "es-cl",
            "es-co",
            "es-cr",
            "es-do",
            "es-ec",
            "es-es",
            "es-gt",
            "es-hn",
            "es-mx",
            "es-ni",
            "es-pa",
            "es-pe",
            "es-pr",
            "es-py",
            "es-sv",
            "es-uy",
            "es-ve",
            "fi-fi",
            "fil-ph",
            "fr-be",
            "fr-bf",
            "fr-bi",
            "fr-bj",
            "fr-ca",
            "fr-cd",
            "fr-ch",
            "fr-ci",
            "fr-cm",
            "fr-dz",
            "fr-fr",
            "fr-gf",
            "fr-gn",
            "fr-gp",
            "fr-ht",
            "fr-ma",
            "fr-mc",
            "fr-ml",
            "fr-mq",
            "fr-ne",
            "fr-rw",
            "fr-sn",
            "fr-tg",
            "fr-tn",
            "id-id",
            "is-is",
            "it-it",
            "ms-bn",
            "ms-my",
            "nb-no",
            "nl-be",
            "nl-nl",
            "pt-ao",
            "pt-br",
            "pt-mz",
            "pt-pt",
            "sv-se"
        ]
    }
}
```