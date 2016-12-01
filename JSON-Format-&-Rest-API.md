GET  
baseurl/npc/generate  
erzeugt random npc  

GET  
baseurl/npc  
gibt alle gespeicherten npcs zurück  

GET  
baseurl/npc/1  
gibt den npc mit der id 1 zurück  

POST  
baseurl/npc  
speichert einen npc, gibt den gespeicherten wieder zurück  

PUT/POST  
baseurl/npc/1  
updatet einen vorhandenen Charakter  

DELETE  
baseurl/npc/1  
löscht einen Charakter  

Füttern der Datenbank
-----------

visuals

personals

firstname

lastname

nickname

Example:
-----------
```
{
	"id":3,
	"firstname":"Peter",
	"lastname":"Müller",
	"nickname":"Der Harte",
	"age":12,
	"gender":"androgyn",

	"visuals": {
		"hair":["lockig","braun"],
		"face":["kacke","bart"]
		"eyes":["grün"]
		"special":["tattoo"]
	}
	"personal":{
		"mood":["verärgert","gestresst"],
		"ethics":["weltverbesserer"],
		"membership":["punk"],
		"relationship":["vergeben"],
		"special":["hinterfotzig"]
	}
}
```