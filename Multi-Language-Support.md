[← Back to User Stories](User-Stories)

---

# Multi-Language Support

# [UR]022-MLS- Multi-Language Support

> As a visitor, I want to switch the application language, so that I can use it in my preferred language.
> 

## Acceptance Criteria:

### [**AC1 – Automatic browser language detection**](https://testsmith-io.github.io/practice-software-testing/#/user-stories/v5?id=ac1-automatic-browser-language-detection)

**Given** I visit the application for the first time
**And** my browser language is set to a supported language (English, German, Spanish, French, Dutch, or Turkish)
**Then** the application automatically displays in my browser's language.

---

### [**AC2 – Unsupported browser language fallback**](https://testsmith-io.github.io/practice-software-testing/#/user-stories/v5?id=ac2-unsupported-browser-language-fallback)

**Given** I visit the application for the first time
**And** my browser language is not one of the supported languages
**Then** the application defaults to English.

---

### [**AC3 – Language selector**](https://testsmith-io.github.io/practice-software-testing/#/user-stories/v5?id=ac3-language-selector)

**Given** I am on any page
**Then** a language selector is available in the navigation bar with: DE, EN, ES, FR, NL, TR.

---

### [**AC4 – Language switch**](https://testsmith-io.github.io/practice-software-testing/#/user-stories/v5?id=ac4-language-switch)

**Given** I select a language from the selector
**Then** all labels, messages, and UI elements update to the selected language.

---

### [**AC5 – Persistence across sessions**](https://testsmith-io.github.io/practice-software-testing/#/user-stories/v5?id=ac5-persistence-across-sessions)

**Given** I have selected a language
**Then** my preference is stored in the browser (localStorage)
**And** on subsequent visits my stored preference takes priority over browser language detection.

---