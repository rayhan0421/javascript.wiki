       
          function traverse(state) {
          handle(state.board);
            if (state.possibleMoves) {
               $.each(state.possibleMoves, function(i, possibleMove) {
                   traverse(possibleMove);
               });
         }
         }

example 2 without recursive

       function traverse(state) {
              var queue = [],
                next = state;
           while (next) {
           if (next.possibleMoves) {
               $.each(next.possibleMoves, function(i, possibleMove) {
                  queue.push(possibleMove);
              });
            }
           next = queue.shift();
        }
       }