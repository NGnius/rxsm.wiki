(Part of RCX's undocumented save structure)

This is a standard JSON text file containing the save's metadata

```Javascript
{
  "GameID": 42,
  "GameName": "Save Name",
  "GameDescription": "Save description",
  "CreatorName": "Player Name"
}
```

**GameID** : integer; the save's (hopefully unique) ID

**GameName** : string; the save's name, usually set by the save's creator

**GameDescription** : string; the save's description, usually set by the save's creator

**CreatorName** : string; the save's creator, usually set by the save's creator