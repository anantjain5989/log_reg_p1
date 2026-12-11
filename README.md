This project is my introduction to logistic regression in a real world scenario where I took an IBM dataset based on consumer info based on the aim to predict the churn rate.
The database had a large variety of inputs such as ("CustomerID", "Count", "Country", "State", "City", "Zip Code",
             "Lat Long", "Latitude", "Longitude", "Churn Label", "Churn Score",
             "CLTV", "Churn Reason", "Churn Value") which were useless for my purpose and needed to be dropped.

The textual data had to be converted into numerical inputs (mainly 1 and 0).

The concept of precision vs recall was rather interesting where prioritizing one meant letting go of the other. This has a significant everyday role as well where subsription based companies realise that getting a new customer is way harder than retaining an existing one and therefore try to focus on recall.
