# Validation Checklist

Before validating your configuration, verify all items:

## Data Types
- [ ] All numeric fields use `decimal` type (never `integer`)
- [ ] All min/max values are strings (e.g., `"100"` not `100`)
- [ ] String fields have `maxLength` defined

## Structure
- [ ] All entities have `abstract: false` (unless base template)
- [ ] Required fields have no ? suffix
- [ ] Optional fields have ? suffix on type
- [ ] All referenced entities are defined

## Coverage Terms
- [ ] Exactly one default option marked with * prefix
- [ ] All coverage terms have `type` (limit or deductible)
- [ ] Options have both `displayName` and `value`

## Automatic Elements (! suffix)
- [ ] Have no required fields without defaults
- [ ] Have no required coverage terms without defaults
- [ ] Meet same criteria for any subelements

## References
- [ ] All coverages in `contents` are defined in `coverages`
- [ ] All coverage terms in `coverageTerms` are defined
- [ ] All charges in `charges` are defined
- [ ] Account types in `eligibleAccountTypes` exist

## Common Errors and Solutions

### "type [Integer] is not defined"
**Solution:** Change `type: "integer"` to `type: "decimal"`

### "min cannot be specified for non-numeric type"
**Solution:** Ensure field type is `decimal` and min/max are strings

### "property 'base' is not defined in schema"
**Solution:** Don't define custom data types; use built-in types

### "Referenced entity not found"
**Solution:** Ensure all referenced coverages, terms, etc. are defined
