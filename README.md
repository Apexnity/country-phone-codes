# 🌍 Country Phone Codes Database

A comprehensive JSON database containing country information including phone codes, ISO codes, emojis, Unicode values, and phone number length validation ranges.

## 📊 Data Structure

Each country entry contains the following fields:

```json
{
    "name": "United States",
    "code": "US",
    "emoji": "🇺🇸",
    "unicode": "U+1F1FA U+1F1F8",
    "countryCode": "+1",
    "phoneLength": [10, 10]
}
```

### Field Descriptions

| Field | Type | Description |
|-------|------|-------------|
| `name` | String | Full country name |
| `code` | String | ISO 3166-1 alpha-2 country code |
| `emoji` | String | Country flag emoji |
| `unicode` | String | Unicode representation of the flag emoji |
| `countryCode` | String | International dialing code (with + prefix) |
| `phoneLength` | Array | `[min_length, max_length]` for phone number validation |

## 🚀 Usage Examples

### JavaScript/Node.js

```javascript
// Load the data
const countries = require('./index.json');

// Find country by ISO code
const findByCode = (code) => countries.find(country => country.code === code);
const usa = findByCode('US');
console.log(usa); // { name: "United States", code: "US", ... }

// Find country by phone code
const findByPhoneCode = (phoneCode) => countries.find(country => country.countryCode === phoneCode);
const germany = findByPhoneCode('+49');
console.log(germany); // { name: "Germany", code: "DE", ... }

// Validate phone number length
const validatePhoneLength = (countryCode, phoneNumber) => {
    const country = findByPhoneCode(countryCode);
    if (!country) return false;
    
    const [min, max] = country.phoneLength;
    const length = phoneNumber.replace(/\D/g, '').length; // Remove non-digits
    return length >= min && length <= max;
};

console.log(validatePhoneLength('+1', '5551234567')); // true (10 digits)
console.log(validatePhoneLength('+49', '123456789')); // false (too short for Germany)
```

### Python

```python
import json

# Load the data
with open('index.json', 'r', encoding='utf-8') as f:
    countries = json.load(f)

# Find country by ISO code
def find_by_code(code):
    return next((country for country in countries if country['code'] == code), None)

usa = find_by_code('US')
print(usa)

# Find country by phone code
def find_by_phone_code(phone_code):
    return next((country for country in countries if country['countryCode'] == phone_code), None)

germany = find_by_phone_code('+49')
print(germany)

# Validate phone number length
def validate_phone_length(country_code, phone_number):
    country = find_by_phone_code(country_code)
    if not country:
        return False
    
    min_length, max_length = country['phoneLength']
    # Remove non-digit characters
    digits_only = ''.join(filter(str.isdigit, phone_number))
    length = len(digits_only)
    
    return min_length <= length <= max_length

print(validate_phone_length('+1', '555-123-4567'))  # True
print(validate_phone_length('+49', '123456789'))     # False
```

### PHP

```php
<?php
// Load the data
$countries = json_decode(file_get_contents('index.json'), true);

// Find country by ISO code
function findByCode($code, $countries) {
    foreach ($countries as $country) {
        if ($country['code'] === $code) {
            return $country;
        }
    }
    return null;
}

$usa = findByCode('US', $countries);
print_r($usa);

// Validate phone number length
function validatePhoneLength($countryCode, $phoneNumber, $countries) {
    foreach ($countries as $country) {
        if ($country['countryCode'] === $countryCode) {
            $min = $country['phoneLength'][0];
            $max = $country['phoneLength'][1];
            $length = strlen(preg_replace('/\D/', '', $phoneNumber));
            return $length >= $min && $length <= $max;
        }
    }
    return false;
}

var_dump(validatePhoneLength('+1', '555-123-4567', $countries)); // true
?>
```

## 📱 Phone Number Validation

The `phoneLength` field provides validation ranges for phone numbers:

- **Single length**: `[10, 10]` - Exactly 10 digits (e.g., US, Canada)
- **Variable length**: `[9, 11]` - Between 9 and 11 digits (e.g., UK, Argentina)
- **Wide range**: `[10, 13]` - Between 10 and 13 digits (e.g., Indonesia)

### Common Phone Length Patterns

| Length Range | Examples | Countries |
|--------------|----------|-----------|
| `[6, 6]` | 6 digits | Andorra, Faroe Islands |
| `[8, 8]` | 8 digits | Denmark, Norway, Singapore |
| `[9, 9]` | 9 digits | Sweden, Poland, Chile |
| `[10, 10]` | 10 digits | US, Canada, Mexico |
| `[10, 11]` | 10-11 digits | UK, Argentina, Brazil |
| `[10, 12]` | 10-12 digits | Germany |

## 🌐 Coverage

This database includes:

- **241 countries and territories**
- All UN member states
- Major territories and dependencies
- Special administrative regions
- Overseas territories

## 📚 Use Cases

- **Phone number validation** in web forms
- **International dialing** applications
- **Country selection** dropdowns with flags
- **Telecommunications** routing systems
- **E-commerce** checkout forms
- **Mobile app** country pickers
- **API development** for international services

## 🔧 Utilities

### Get all unique phone codes
```javascript
const uniquePhoneCodes = [...new Set(countries.map(c => c.countryCode))];
```

### Group countries by phone code
```javascript
const groupedByPhoneCode = countries.reduce((acc, country) => {
    const code = country.countryCode;
    if (!acc[code]) acc[code] = [];
    acc[code].push(country);
    return acc;
}, {});
```

### Find countries with specific phone length
```javascript
const tenDigitCountries = countries.filter(c => 
    c.phoneLength[0] === 10 && c.phoneLength[1] === 10
);
```

## 📄 Data Sources

- ISO 3166-1 for country codes
- ITU-T E.164 for international phone numbering
- Unicode Standard for emoji representations
- National telecommunications authorities for phone length validation

## 🤝 Contributing

To contribute updates or corrections:

1. Verify information with official telecommunications authorities
2. Ensure phone length ranges are accurate for the country
3. Follow the existing JSON structure
4. Test validation with real phone numbers

## 📝 License

This data is provided as-is for educational and development purposes. Please verify critical information with official sources before use in production systems.

## 🔄 Last Updated

November 2025

---

**Note**: Phone number formats and lengths can change. Always validate against current telecommunications regulations for production use.