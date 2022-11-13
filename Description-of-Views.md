
# Logical View

***

State Diagram
1. 
* A signup page is opened and the user enters their credentials in the text fields
* Click the signup button to send the credentials to firebase auth
* Then receive an alert that the user signed up
2.
* A login page is opened then the user enters their credentials in the text fields
* click the login button  to verify the user's credentials 
* If credentials are correct the user will be logged other the user will re-enter login details
3.
* User opens the forgot password page and enters their email
* Click the forgot password button to send the reset link 
![state01](https://user-images.githubusercontent.com/98707245/188969589-03be9460-5f6e-4b7e-b21a-8f28bc94e615.png)
![StateDiagram drawio](https://user-images.githubusercontent.com/85492527/192503767-c0ffbf1f-32da-4286-ad94-316f0f1016cf.png)
![add page drawio](https://user-images.githubusercontent.com/85492527/192504881-0367aedb-0dfd-4403-9326-ad418d23796b.png)
![profilepage drawio](https://user-images.githubusercontent.com/85492527/192504926-bf643f02-108c-466f-aacf-faa4ba0aedc8.png)
![tradebutton drawio](https://user-images.githubusercontent.com/85492527/197948938-f5118580-efff-4512-b4e4-d6a4e61966fe.png)

# Development View

***
Component Diagram
* The Diagram below indicates the interaction of the login component, signup component, forgot password component, and firebase. Firebase handles all the requests required by components of the automatically

![component diagram](https://user-images.githubusercontent.com/98707245/187045599-894c2870-e5d0-4c39-81b2-caa00670edf5.png)
![addcomp drawio](https://user-images.githubusercontent.com/85492527/192505122-3328c006-bca3-4f5f-8888-59e4d3f613a4.png)
![profilecomp drawio](https://user-images.githubusercontent.com/85492527/192505146-ce67803b-a2a5-4af0-8b46-8a91bd52f115.png)
![wishlisthome drawio](https://user-images.githubusercontent.com/85492527/195055282-c0285ccc-c4da-4d31-81a7-7dabea77882b.png)
![tradecomp drawio](https://user-images.githubusercontent.com/85492527/197997504-3692e168-5d86-472f-ab4c-ea1c6f4d1258.png)
![chatcompdiagram](https://user-images.githubusercontent.com/85492527/201544214-d61b10fc-1513-4f3b-8475-2a6543a73df1.png)

# Process View

***
Sequence Diagram
* The app captures login, signup, and forgot password credentials and the server sends a request to the firebase then notify the firebase notifies the server of the response which in turn notifies the user on the app
![sequence diagram](https://user-images.githubusercontent.com/98707245/187045658-2f29f5ab-4ede-4b39-8908-dd1d25f76fc5.png)
![profilesequence drawio](https://user-images.githubusercontent.com/85492527/192505489-2cda57af-ee7b-43e6-8305-ab792bff596c.png)
![sequenceadd drawio](https://user-images.githubusercontent.com/85492527/192505495-90308d3e-68bf-4f0d-9aad-f0d3fcd31132.png)
![sequencehp drawio](https://user-images.githubusercontent.com/85492527/192505500-3ef251af-d799-4813-8234-0567e436d786.png)
![wishlist drawio](https://user-images.githubusercontent.com/85492527/195052180-1a47569c-cf38-483b-a362-5505c289e501.png)
![tradebutseq drawio](https://user-images.githubusercontent.com/85492527/197993092-e87fec9a-5f91-4b40-a52d-b65c88df0c35.png)
![chatseq drawio](https://user-images.githubusercontent.com/85492527/201537997-a15a4aec-4ff3-40f8-bd9f-c2ecd28b3c92.png)



# Physical View

***
 Deployment Diagram
* The end-user performs functions by sending requests to firebase through HTTP requests.
![deployment diagram](https://user-images.githubusercontent.com/98707245/187045936-c79fb8ac-f0b4-4464-bc21-eb8fc8736ac2.png)


# Scenarios
Use Case Diagram
* The end users are able to signup, log in, and reset their password
![use case diagram](https://user-images.githubusercontent.com/98707245/187045717-67c99e05-462c-40af-94eb-f2dcec239143.png)
![UseCase drawio](https://user-images.githubusercontent.com/85492527/192505635-d083434d-5ecb-4ea1-8e0d-b149517d9d58.png)
![UseCase3 drawio](https://user-images.githubusercontent.com/85492527/195039694-bf71405e-7ffd-4f9d-a48a-acd30c971796.png)
------
![UseCase drawio](https://user-images.githubusercontent.com/85492527/197999468-a4ad6467-746e-4809-bee8-604c4ec318d0.png)

