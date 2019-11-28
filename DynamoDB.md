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
                        "correct": "2, 3"
                    },
                    {
                        "no": 2,
                        "question": "Biggest dissapointment in your life?"
                    }
                ]
        }
    ],
    "candidate_ids": [222222222222222, 33333333333333, 444444444444]
}
```

Rozwiązany test:
```javascript
{
    id: 1, // generowane automatycznie przez API
    test_id: 11111111111111111111, 
    candidate_id: "22222222222222222", //congito id
    answers: [
        {
            no: 1,
            answer: "3"
        },
        {
            no: 2,
            answer: "This test"
        }
    ]
}
```

