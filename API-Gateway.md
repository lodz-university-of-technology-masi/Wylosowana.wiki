Schemat endpointów API:

/tests
 - GET: zwraca wszystkie testy
 - POST: przyjmuje test zgodny ze schemą z pliku /handlers/models/testInputModel.json
 
 /{id}
  - GET: zwraca test o id {id}

 /answers
  - POST: przyjmuje odpowiedzi z testu zgodny ze schemą z pliku /handlers/models/answerInputModel.json
  /{testId}
   - GET: zwraca wszystkie zapisane rozwiązania testu o id {id}

 /candidates
  /{login}
   - GET: zwraca wszystkie testy, przypisane użytkownikowi {login}

Jeśli któregoś pliku z modelem/kodem lambdy nie ma w /handlers/lambdas albo /handlers/models, to trzeba szukać na branchach z "api" w nazwie, np. api-dev