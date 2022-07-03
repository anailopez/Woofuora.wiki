# Woofoura store shape

```js
store = {
    session: {},
    topicsDetail: {
       topidId: {
          topicData,
          user: {userData of author},
          questions: {
             questionId: {
                 questionData,
                 user: {userData of author},
                 answers: {
                    answerId: {
                         answerData,
                         user: {userData of author}
             }
           }
         }
       }
    },
    questionDetail: {
        questionId: {
                questionData,
                user: {userData of author},
                answers: {
                    answerId: {
                            answerData,
                            user: {userData of author}
                    },
                    OrderedAnswers: []
                }
        }
    },
    allQuestions: {
        questionId: {
            questionData,
            user: {userData of author}
        },
        OrderedQuestions: []
    }
}
```