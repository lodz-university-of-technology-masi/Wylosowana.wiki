#Dokumenty DynamoDB

Definicja testu:
```javascript
{
    "testName": "nazwa",
    "langs": [
        {
            "lang": "EN",
            "questions": [
                    {
                        "no": 1,
                        "question": "How dare you?",
                        "answers": ["With aplomb", "Oh, I dare", "Easily", "lmao"],
                        "correct": ["2", "3"]
                    },
                    {
                        "no": 2,
                        "question": "Biggest dissapointment in your life?"
                    }
                ]
        }
    ],
    "candidateLogins": ["AndrzejLopez123", "SwietyMikolaj14", "ofensywnyTatarak7"]
}
```

Rozwiązany test:
```javascript
{
    "testId": "A654asd635a4sd65as4d65as4d65as4d6a5sd4a6sd54a6s5d4a6s5d4", 
    "login": "ofensywnyTatarak7", 
    "lang": "EN",
    "answers": [
        {
            "no": 1,
            "answers": ["3", "0"]
        },
        {
            "no": 2,
            "answer": "This test"
        }
    ]
}
```

