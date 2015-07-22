# OVCHTTPManager

## modelClassesByResourcePath

```objc
+ (NSDictionary *)modelClassesByResourcePath {
     return @{
         @"/users/*": [GTHUser class],
         @"/orgs/*": [GTHOrganization class]
     };
 }
```