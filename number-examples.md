`schema.contrib.number` provides helpers for building number validators

    (ns my.app
      (:require [schema.contrib.number :as num]))

    (def schema
      {:rev-share (num/between 0 1)
       :age (num/gt 21)
       :income (num/lt 100000)})
