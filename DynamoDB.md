#Dokumenty DynamoDB

Definicja testu:
```javascript
{
    "id": 54564321 //generowane automatycznie przez API 
    "testName": "nazwa",
    "langs": [
        {
            "lang": "EN",
            "questions": [
                    {
                        "no": 1,
                        "question": "How dare you?",
                        "answers": ["With aplomb", "Oh, I dare", "Easily", "lmao"],
                        "correct": [2, 3]
                    },
                    {
                        "no": 2,
                        "question": "Biggest dissapointment in your life?"
                    }
                ]
        }
    ],
    "candidate_logins": ["AndrzejLopez123", "SwietyMikolaj14", "ofensywnyTatarak7"]
}
```

Rozwiązany test:
```javascript
{
    id: 1, // generowane automatycznie przez API
    testId: 11111111111111111111, 
    login: "ofensywnyTatarak7", //congito login
    answers: [
        {
            no: 1,
            answers: [3, 0]
        },
        {
            no: 2,
            lang: "EN",
            answer: "This test"
        }
    ]
}
```

