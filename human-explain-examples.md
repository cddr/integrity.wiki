

`schema.contrib.human` provides functions that produce errors intended
for end-users

    (ns my.app
      (:require [schema.contrib.human :as hum]
                [schema.contrib.number :as num]
                [schema.core :as s]))
    
    (defn show-errors [input-val]
      (human-explain (s/check
                       {:name s/Str
                        :age (num/gt 21)})
        input-val))
    
    (show-errors {:name "foo" :age 25})
    =>nil
    
    (show-errors {:name 42 :age 25})
    42 is not a valid java.lang.String
    =>nil
    
    (show-errors {:name "Billy the kid" :age 18})
    18 is not gt 21
    =>nil
    
    (defn show-composite-errors [input-val]
      (human-explain (s/check
                       {:yolo (s/either
                                s/Str
                                (num/lt 42))})
        input-val))
    
    (show-errors {:yolo 100})
    100 fails all of the following:-
      it is not a java.lang.String
      it is not lt 42
    =>nil
