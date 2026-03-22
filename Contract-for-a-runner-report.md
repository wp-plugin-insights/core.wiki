```{
  "grade": "A",
  "score": {
    "grade": "A",
    "numeric": 92,
    "reasoning": "The top 10 languages are fully translated"
  },
  "metrics": {
    "detected": 312,
    "compliant": 265,
    "non_compliant": 47,
    "compliance_ratio": 0.85
  },
  "capabilities": {
    "supported_locales": ["en_US", "nl_NL", "de_DE"]
  },
  "issues": {
    "high": 1,
    "medium": 2,
    "low": 1,
    "trivial": 10,
    "top": [
      {
        "code": "i18n.unwrapped_strings",
        "message": "47 strings are not translatable"
      }
    ]
  },
  "details": {
    "supported_locales": {
      "type": "list",
      "label": "Supported locales",
      "value": ["en_US", "de_DE", "nl_NL"],
      "display": {
        "component": "badges"
      }
    },
    "coverage_by_locale": {
      "type": "map",
      "label": "Coverage by locale",
      "value": {
        "de_DE": 100,
        "nl_NL": 98,
        "fr_FR": 82
      },
      "display": {
        "component": "table",
        "columns": ["locale", "coverage"]
      }
    }
  }
}```