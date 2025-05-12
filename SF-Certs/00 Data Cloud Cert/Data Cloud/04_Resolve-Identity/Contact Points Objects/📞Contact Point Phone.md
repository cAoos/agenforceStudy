| Attribute                   | API Name                            |
| --------------------------- | ----------------------------------- |
| Contact Point Phone ID (PK) | `ssot__Id__c`                       |
| Formatted E164 Phone Number | `ssot__FormattedE164PhoneNumber__c` |
| Party (FK)                  | `ssot__PartyId__c`                  |

🔗 **Mapping**:

```
ContactPointPhone.Party → Individual.ID`
```