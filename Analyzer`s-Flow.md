We used the WrnchAI API provided at the hackathon. Their API is a face recognition API. For our analysis, we simply tried many different pictures and started from there. No training was done in this hackathon. However, it would be a good idea to train faces when doing that type of algorithm.

We first take a picture from our phone on the mobile application. As a result, we get a notification on the mobile application saying if the person is awake or not. During that process, the picture taken goes through the WrnchAI API and analyzes the picture this way:

### Picture Sent:

<img width="429" alt="person" src="https://user-images.githubusercontent.com/37888675/65904608-cdd92f00-e38c-11e9-8787-54a10fcb2fed.jpg">

### Picture Outputted from WrnchAI`s API:

<img width="429" alt="person" src="https://user-images.githubusercontent.com/37888675/65904081-b2215900-e38b-11e9-9b12-48425a7335b3.png">

Afterwards, the analyzer in the backend analyzes the picture so that the dots are mapped to the parts of the body for a face. When we know that information, we can analyze and see if the previous picture taken changed from the current one. If it did by a lot, we know that the user is tired or awake. The y direction of the eyes are a great indicator if the user fell asleep or is still awake.
If the application gets a response where there are no dots or less dots than needed, then we for sure know that we:

1. Have no face in the picture OR
2. The person fell asleep since his face may be down on the frame of the picture.

Therefore, with all this information, the analyzer sends a response back to the mobile application with the proper answer from the analyzer.