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