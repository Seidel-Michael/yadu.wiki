```json
{
    "name": "Mitglieder",
    "id": "mitglieder",
    "icon": "fas fa-users",
    "active": true,
    "fields": [
        {
            "primarykey": true,
            "name": "Mitgliedsnummer",
            "id": "mitgliedsnummer",
            "type": "string",
            "mandatory": true

        },
        {
            "name": "Titel",
            "id": "titel",
            "type": "string",
            "mandatory": false
        },
        {
            "name": "Anrede",
            "id": "anrede",
            "type": "enum",
            "mandatory": true,
            "values": ["Herr", "Frau"]
        },
        {
            "name": "Vorname",
            "id": "vorname",
            "type": "string",
            "mandatory": true
        },
        {
            "name": "Nachname",
            "id": "nachname",
            "type": "string",
            "mandatory": true
        },
        {
            "name": "E-Mail",
            "id": "mail",
            "type": "email",
            "mandatory": false
        },
        {
            "name": "Adresse",
            "id": "addresse",
            "type": "address",
            "mandatory": true,
        },
        {
            "name": "Geburtsdatum",
            "id": "geburtsdatum",
            "type": "date",
            "mandatory": true
        },
        {
            "name": "Handynummer",
            "id": "handynummer",
            "type": "phonenumber",
            "mandatory": false
        },
        {
            "name": "Telefonnummer",
            "id": "telefonnummer",
            "type": "phonenumber",
            "mandatory": false
        },
        {
            "name": "Eintrittsdatum",
            "id": "eintrittsdatum",
            "type": "date",
            "mandatory": true,
        },
        {
            "name": "Ehepartner",
            "id": "ehepartner",
            "type": "link",
            "mandatory": false
        },
        {
            "name": "Beitragsklasse",
            "id": "beitragsklasse",
            "type": "enum",
            "mandatory": true,
            "values": ["Schüler", "Ehepaar", "Rentner", "Vollverdiener"]
        },
        {
            "name": "Zahlart",
            "id": "zahlart",
            "type": "enum",
            "mandatory": true,
            "values": ["SEPA", "Überweisung"]
        },
        {
            "name": "Mandatsreferenz",
            "id": "mandatsreferenz",
            "type": "string",
            "mandatory": { 
                "type": "ifvalue",
                "field": "zahlart",
                "value": "SEPA"
            },
            "disabled": { 
                "type": "ifnotvalue",
                "field": "zahlart",
                "value": "SEPA"
            }
        },
        {
            "name": "Schlüssel",
            "id": "schluessel",
            "type": "stringlist",
        }
    ],
    "layouts": {
        "table": {
            "fields": ["mitgliedsnummer", "vorname", "nachname"]
        },
        "detail": {
                "type": "panel",
                "content": {
                    "type": "section",
                    "label": "Stammdaten",
                    "content": [
                        {
                            "type": "multicolumn",
                            "content": [
                                {
                                    "type": "fields",
                                    "direction": "vertical",
                                    "content": ["mitgliedsnummer", "vorname", "nachname"]
     
                                }
                                {
                                    "type": "fields",
                                    "direction": "vertical",
                                    "content": ["adresse"]
                                }
                            ]
                        },
                        {
                            "type": "section",
                            "label": "Geld",
                            "content": [
                                {
                                    "type": "fields",
                                    "direction": "vertical",
                                    "content": ["bezahlart", "mandatsferenz", "beitragsklasse"]
                                }
                            ]
                        }
                    ]
                }
        }
    },
    "permissions": [
        {
            "group": "admin",
            "fields": "all",
            "queries": "all",
            "edit": true,
            "delete": true,
            "add": true
        },
        {
            "group": "brief",
            "fields": ["titel", "anrede", "vorname", "nachname", "adresse"],
            "queries": ["briefe"],
            "edit": false,
            "delete": false,
            "add": false
        },
        {
            "group": "newsletter",
            "fields": ["email"],
            "queries": ["newsletter"],
            "edit": false,
            "delete": false,
            "add": false
        }
    ],
    "queries": [
        {
            "name": "Ohne SEPA",
            "id": "ohnesepa",
            "selectors": [
                {
                    "type": "ifnotvalue",
                    "field": "zahlart",
                    "value": "SEPA"
                }
            ],
            "fields": "all"
        },
        {
            "name": "Briefverteilung",
            "id": "briefe",
            "selectors": [],
            "fields": ["titel", "anrede", "vorname", "nachname", "adresse"]
        },
        {
            "name": "Newsletter",
            "id": "newsletter",
            "selectors": [],
            "fields": ["email"]
        }
    ]
}
```