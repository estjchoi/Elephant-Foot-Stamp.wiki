Overview of WeChat public platform development

The WeChat public platform is a platform for operators to provide information and services to WeChat users through the public number. The public platform development interface is the basis for providing services. Developers can read the public number and obtain interface rights in the public platform website. This interface documentation to help with development.

In order to identify users, each user will generate a secure OpenID for each public number. If you need to share users between multiple public accounts and mobile applications, you need to go to the WeChat open platform to bind these public numbers and applications to Under an open platform account, after binding, a user has multiple OpenIDs for multiple public accounts and applications, but he has only one UnionID for all public accounts and applications under the same open platform account. Management - Get User Basic Information (UnionID Mechanism) documentation for details.

Please note to developers:

1. WeChat public platform development refers to the development of business for WeChat public account. For the development of mobile applications, PC-side websites, and third-party platforms of the public (for public operators of all walks of life), please go to WeChat open platform. In.

2. Before applying for the certification public number, you can apply for the system through the test number, quickly apply for an interface test number, and immediately start interface test development. 3. In the development process, you can use the interface debugging tool to debug some interfaces online.

4, each interface has a daily interface call frequency limit, you can view the specific frequency in the public platform official website - developer center. 5. When there is a problem in the development, the return code can be called through the interface, and the alarm troubleshooting guide (the interface alarm can be set at the public platform official website - developer center) to find and solve the problem.

6. The public platform calls the interface with the access_token as the interface to call the interface. The access of all interfaces needs to obtain the access_token first. The access_token is valid within 2 hours. It needs to be re-acquired after the expiration, but the number of acquisitions within one day is limited. The developer needs to store it by itself. See the Get Interface Calling Credentials (access_token) document.

7. The public platform interface call only supports 80 ports.

The public number mainly provides services to users through public message conversations and public page pages. The following two situations are introduced:

1. Public number message session

The public number is in the form of a contact of the WeChat user, and the message session is the basis for the interaction between the public number and the user. At present, there are mainly types of message services in the public number, which are used in different scenarios.

1) Group message: The public number can send messages to the user group at a certain frequency (subscription number is 1 time per day, service number is 4 times per month), including text messages, graphic messages, pictures, videos, voices, and so on.

2) Passive reply message: After the user sends a message to the public number, the WeChat server will send the message to the server address set by the developer in the developer center in advance (the developer needs to verify the authenticity of the message), and the public number can be 5 seconds. Within the reply, you can reply to a message, or you can reply to the command to tell the WeChat server that this message will not be replied. The passive reply message can be set to encrypt (set in the developer center of the public platform official website, after setting, according to the message encryption and decryption document for processing. The call of the other three kinds of messages is not the return of the request because it is an API call, so it is not needed Add and decrypt).

3) Customer service message: Within 48 hours after the user sends a message to the public number, the public number can send an unlimited number of messages to the user, mainly for the customer service scene. The user's behavior triggers event push. Some event push is to support the public number to send customer service messages. For details, see WeChat Push Message and Event Description Document.

4) Template message: When a service notification (such as a card reminder, a service reservation success notification, etc.) needs to be sent to the user, the public number can actively send a message to the user with a specific content template.

2. The website of the public number

Many complex business scenarios require the provision of services through web pages. In this case, you need to use:

1) The webpage authorization obtains the basic information of the user: through the interface, the basic information of the user can be obtained (the user's OpenID is obtained without the user's consent, and the user's basic information is required to obtain the user's consent)

2) WeChat JS-SDK: It is a toolkit for developers to use WeChat native function through JavaScript code on the webpage. Developers can use it to record and play WeChat voice on the webpage, monitor WeChat sharing, upload mobile phone local pictures, take photos, etc. ability.

Typical case introduction
The public account worth learning is mainly the service number. Try to list and introduce the following:

China Merchants Bank Credit Card Center



If you are a cardholder, you can quickly check credit card bills, quotas and points; quick repayment, application billing instalment; WeChat transfer manual service; credit card consumption, WeChat free pen reminder. If you are not a cardholder, you can do it on WeChat!

The China Merchants Bank public number guides the user to securely bind their own micro-signals and credit card numbers through a prompt message. The user can query the bill, collect the card notification, etc. through the public number, which is a function implemented by the CMB developer through the public number interface.

China Southern Airlines



You can check-in, pick a seat, check flight information, check the weather in the destination city, and provide professional services to Pearl members.

The Southern Airlines public number allows users to bundle Pearl membership services with micro-signals. Users can book flights, check orders, and even boarding passes through the public number.

Guangdong Unicom



You can bind mobile phone number, credits, package amount, mobile Internet traffic, WeChat exclusive traffic query, customer service consultation in WeChat.

Guangdong Unicom public number can be bound to the mobile phone number to query traffic, packages and other functions. Guangdong Unicom is also working closely with WeChat to purchase WeChat Waka to get the five privilege of WeChat.

