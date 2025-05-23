The following rules need to be migrated to the new validation framework.

# Instructions
1. Review the list of rules to be migrated
2. Add your name in the Volunteer column to let others know you're working on the validator
3. Submit a PR!
4. (optional) Update the status on this tracker.

# Tracker
See [UsdUtilsComplianceChecker migration GitHub Project](https://github.com/orgs/PixarAnimationStudios/projects/3)

# Helpful References
- [USD Validation Proposal](https://github.com/PixarAnimationStudios/OpenUSD-proposals/proposals/usd-validation-framework) [Recording](https://wiki.aswf.io/display/WGUSD/Presentations)
- [usdCore example](https://github.com/PixarAnimationStudios/OpenUSD/blob/dev/pxr/usd/usd/coreValidators.cpp)
- [usdShade example](https://github.com/PixarAnimationStudios/OpenUSD/blob/dev/pxr/usd/usdShade/validators.cpp)

# Best Practices
* “Keyword” metadata for a validator belonging to a schemaDomain should be: <SchemaDomain>Validators , Example: UsdCoreValidators, UsdShadeValidators.
* Prefix plugin based validators with plugin name. Example: “usd:CompositionErrorTest”, “usdShade:ShaderSdrCompliance”.
* Provide public tokens for validator name and keyword metadata. Examples: [usdCore]( https://github.com/PixarAnimationStudios/OpenUSD/blob/dev/pxr/usd/usd/validatorTokens.h) | [usdShade](https://github.com/PixarAnimationStudios/OpenUSD/blob/dev/pxr/usd/usdShade/validatorTokens.h)
* Logical encapsulation of Validator rules.
* Granular validation rules using PrimValidateTask vs StageValidateTask (for improved performance)
