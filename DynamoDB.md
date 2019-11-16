#Dokumenty MongoDB

Definicja testu:
```javascript
{
    id: ObjectId("wygenerowane"),
    testName: "nazwa",
    langs: [
        {
            lang: "EN",
            questions: [
                    {
                        no: "1",
                        question: "How dare you?",
                        answers: ["With aplomb", "Oh, I dare", "Easily", "lmao"],
                        correct: "2, 3" //array indices
                    },
                    {
                        no: "2",
                        question: "Biggest dissapointment in your life?"
                    }
                ]
        }
    ],
    candidate_ids: ["222222222222222", "33333333333333", "444444444444"] //congito id
}
```

Rozwiązany test:
```javascript
{
    _id: ObjectId("wygenerowane"),
    test_id: "11111111111111111111", 
    candidate_id: "22222222222222222", //congito id
    answers: [
        {
            no: "1",
            answer: "3"
        },
        {
            no: "2",
            answer: "This test"
        }
    ]
}
```

