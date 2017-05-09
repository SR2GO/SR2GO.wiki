#Export to SquadManager
In Chummer 5 choose export and then export to squad manager to get a xml file with a structer like this. Your file should be longer. This is a minimalistic version.

```xml
{
    "Name": "John Doe",
    "Story": "",
    "Metatype": "Dwarf",
    "Money": 999.99,
    "Karma": {
        "Total": 2,
        "Remaining": 2
    },
    "Awakened": "Adept",
    "Magic": 6,
    "Essence": 6,
    "Edge": 3,
    "Damage": {
        "Physical": 0,
        "Stun": 0
    },
    "Attributes": {
        "Name": {
            "Natural": 3,
            "Augmented": 3,
            "Natural Maximum": 6
        }
    },
    "Skills": {
        "Name": {
            "Rank": 6,
            "Linked Attribute": "Intuition"
        }
    },
    "Qualities": {
        "Name": {
            "Type": "positive",
            "Cost": 8
        }
    },
    "Contacts": {
        "Name": {
            "Connection": 3,
            "Loyality": 4,
            "Type": "Hacker",
            "Description": ""
        }
    },
    "Armors": {
        "Name": {
            "Active": True,
            "Armor": 12,
            "Capacity": 12
        }
    },
}
    
}
  <Character>
    <Name>Charactername</Name>
    <Story>
</Story>
    <Metatype>Norm</Metatype>
    <Money>1234</Money>
    <TotalKarma>2</TotalKarma>
    <RemainingKarma>2</RemainingKarma>
    <Awakened>Magician</Awakened>
    <Magic>6</Magic>
    <Essence>6</Essence>
    <Edge>3</Edge>
    <Passes>1</Passes>
    <CurrentPhysicalDamage>0</CurrentPhysicalDamage>
    <CurrentStunDamage>0</CurrentStunDamage>
    <Attributes>
      <Attribute type="NameOfAttribute">
        <naturalValue>3</naturalValue>
        <augmentedValue>3</augmentedValue>
        <naturalMaximum>6</naturalMaximum>
      </Attribute>
    </Attributes>
    <Skills>
      <Skill name="NameOfSkill">
        <Rank>6</Rank>
        <LinkedAttribute>Intuition</LinkedAttribute>
      </Skill>
    </Skills>
    <Qualities>
      <Quality name="NameOfPositivQuality" type="positive" costs="0" />
      <Quality name="NameOfNegativQuality" type="negative" costs="8" />
    </Qualities>
    <Contacts>
      <Contact name="NameOfContact" connection="3" loyalty="4">
        <Type>Connection</Type>
        <Description></Description>
      </Contact>
    </Contacts>
    <Armors>
      <Armor Name="ItemName" active="true">
        <Ballistic></Ballistic>
        <Impact></Impact>
      </Armor>
    </Armors>
  </Character>
</Shadowrun>
```

The according JSON version : 
```json
<Shadowrun xmlns="http://www.stauer-online.de/sr/characters.xsd">
  <Character>
    <Name>Charactername</Name>
    <Story>
</Story>
    <Metatype>Norm</Metatype>
    <Money>1234</Money>
    <TotalKarma>2</TotalKarma>
    <RemainingKarma>2</RemainingKarma>
    <Awakened>Magician</Awakened>
    <Magic>6</Magic>
    <Essence>6</Essence>
    <Edge>3</Edge>
    <Passes>1</Passes>
    <CurrentPhysicalDamage>0</CurrentPhysicalDamage>
    <CurrentStunDamage>0</CurrentStunDamage>
    <Attributes>
      <Attribute type="NameOfAttribute">
        <naturalValue>3</naturalValue>
        <augmentedValue>3</augmentedValue>
        <naturalMaximum>6</naturalMaximum>
      </Attribute>
    </Attributes>
    <Skills>
      <Skill name="NameOfSkill">
        <Rank>6</Rank>
        <LinkedAttribute>Intuition</LinkedAttribute>
      </Skill>
    </Skills>
    <Qualities>
      <Quality name="NameOfPositivQuality" type="positive" costs="0" />
      <Quality name="NameOfNegativQuality" type="negative" costs="8" />
    </Qualities>
    <Contacts>
      <Contact name="NameOfContact" connection="3" loyalty="4">
        <Type>Connection</Type>
        <Description></Description>
      </Contact>
    </Contacts>
    <Armors>
      <Armor Name="ItemName" active="true">
        <Ballistic></Ballistic>
        <Impact></Impact>
      </Armor>
    </Armors>
  </Character>
</Shadowrun>
```