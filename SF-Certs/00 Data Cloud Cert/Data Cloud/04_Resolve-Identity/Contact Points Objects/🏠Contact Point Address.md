| Attribute                     | API Name                   |
| ----------------------------- | -------------------------- |
| Contact Point Address ID (PK) | `ssot__Id__c`              |
| Address Line 1                | `ssot__AddressLine1__c`    |
| City                          | `ssot__CityId__c`          |
| Postal Code                   | `ssot__PostalCodeId__c`    |
| State/Province                | `ssot__StateProvinceId__c` |
| Party (FK to Individual)      | `ssot__PartyId__c`         |

🔗 **Mapping**:

```
ContactPointAddress.Party → Individual.ID
```

