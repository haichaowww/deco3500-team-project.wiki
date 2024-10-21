## 4a. Design Prototype: Stand-up One
### The content and format of the presentation
<img width="917" alt="image" src="https://github.com/user-attachments/assets/fd540f28-787f-4dab-8da4-f6b75b4a7308">

###  Draft of the presentation
####  1. Shuo Zheng: Questionnaire & Observation
Before this week, we mainly found design opportunities through user survey results. The survey showed that most young people still like to plan and travel with friends. Besides the personalized user features we first thought of, we also found many problems and new design opportunities. For example, many people rely on social media for information and suggestions, which makes it hard to gather and compare information and to coordinate travel plans with their companions. This suggests that features like trip collaboration, personalized recommendations, smart route planning, and budget management could be helpful. We also noticed that users spend a lot of time collecting and comparing information, which reveals more design opportunities, and we discussed these findings.

#### 2. Xixi Hu: Interview & User Persona & Scenario
Our research shows that young travelers prioritize authentic experiences, social connectivity, and flexibility in their trips while valuing efficiency. However, they’re frustrated by fragmented tools, inaccurate expectations, and difficulties coordinating group plans. To address these, we propose an all-in-one platform that integrates AI-driven planning, real-time updates, weather forecasting, and collaborative features. This app will streamline travel planning and offer personalized recommendations, making the entire process more seamless and enjoyable.

#### 3. Haichao Wang: User Story & Design
We designed a multi-person online travel planning platform on the mobile terminal, where users can add all kinds of information needed for travel online, including air tickets, hotels, restaurants, activities, etc. This is a real-time dynamic plan. The system will generate a balanced plan based on the content added by the user. The plan will be generated based on many factors, including local real-time weather, user arrival time, location of various places, distance, and some things like that. It solves the problem of multi-person online collaboration and the diversity of college students travel purposes while helping users integrate all travel information, avoiding information load, and providing real-time plan adjustments.

#### 4. Boyu Peng: Mid-fidelity Prototype
Currently, some of the features I designed can help users and their travel companions create travel plans together. In the 'explore' section, they can discover interesting attractions and add them to a shared travel itinerary. 'Explore' is presented in the form of a map or list. In the travel plans, all the user's travel history is stored. The plans are presented in a timeline format, co-created by users in the group, with detailed records of the itinerary, each time and location, and even precise recording of flight times and the duration of travel between locations. 
Later, I will also create a 'discover' section, which is about social interactions among users, including sharing travel experiences or discussing and sharing with strangers.  


#### 5. Yuteng Niu: Project Progress in Wiki
I am responsible for organizing and uploading all of our team's documents, weekly progress, and task allocations to the Wiki; this and future project presentations will also be presented through the Wiki. Here are all the processes and detailed task allocations of our group starting from week five. 
In the past two weeks, our group completed user research and a mid-fidelity prototype. We plan to use this prototype for user testing next, then adjust our functions based on the results. Some features may be too complex to implement, but we will consider presenting them using alternative prototype approaches.

###  Feedback from tutors
1. We were advised to begin thinking more deeply about the functional construction of the project, specifically focusing on the social and mobile features we plan to implement. The tutors emphasized that it is important to clearly define how these social and mobile functionalities will work in practice and how they will enhance the overall user experience. This includes ensuring that the platform can support real-time interaction, collaboration, and mobile accessibility, which are critical for our target audience.
2. Additionally, the tutors stressed the importance of moving from a mid-fidelity prototype to a fully functional version, encouraging us to think not just about the visual design but also about the technical aspects needed to bring the prototype to life.
3. During the session, we raised questions about how to achieve multi-user online interaction, a key aspect of the platform’s collaborative features. In response, the tutors recommended exploring two specific tools: Expo for building mobile applications and WebSocket for enabling real-time, bidirectional communication between users. These tools will be essential in building a seamless, interactive experience for multiple users.<br>
This feedback will guide our next steps in refining the project, ensuring that both the technical and design aspects are aligned with the overall project goals.
## 4b. Design Prototype: Stand-up Two

###  Draft of the presentation
####  1. Xixi Hu: Presented user feedback from the user evaluation
In our recent user interface evaluation using the Think Aloud method, we received some valuable feedback:
First, users were generally satisfied with the itinerary structure but suggested we highlightkey events, like flights and reservations, to make them stand out more.
<br>They also pointed out that some functions are too scattered, making it hard to find what they need. Additionally, the lack of an in-app chat disrupted the planning process, and many requested a travel expense tracker for group trips. Lastly, users found it challenging to estimate travel times between destinations on the map.

#### 2. Shuo Zheng: Presented the functionality iterations of the prototype
Based on feedback from prototype testing, we made several updates. Many users mentioned that key features were too scattered, so we redesigned the main interface to centralize essential functions for easier access. Real-time communication during collaborative trip planning was also a common issue, so we added a chat window to improve interaction. Additionally, we implemented a bill management feature to automatically calculate group travel expenses and show how much each member needs to pay. Lastly, we added photo sharing and a travel checklist to enhance the overall user experience.

#### 3. Haichao Wang: Presented the development progress of the current functional prototype
This is the website we made based on our Figma prototype. The purpose is to achieve multiplayer working online together. However, from now on, I have only done the layout of the web interface and the main function we designed.
<br>First is our homepage. You can see the 4 buttons we designed for it. The main function is this plan, which is the main function we designed for the problems we found. The other buttons are just pictures. In order to meet our design concept for social and mobile, we added a real-time chat box to the homepage to help users have real-time communication. Click the plans button and we will come to our plan page. Here, you can add your favourite attractions to the plan. Our goal is to support multiple people to work together to make their common plan. For example, in this column, you can add the number of days, depending on how many days users want to stay, and then you can add attractions to the plan for each day. Here I have only made very limited choices for demonstration. and then when you finish adding things to your plan, we also design a map to check the plan and to visualise the route. In our design, this route is generated by the system, and the system will work out the most reasonable route.

#### 4. Boyu Peng: Explained challenges encountered during development
I have redone the message page and added shortcut buttons for four functions. I also redesigned the navigation bar on each page, removing features that were not designed and replacing them with a simple map button that allows users to quickly access the main functions of our software on any page.
<br>In terms of coding, we have established most of the UI parts of this product, and the difficulty we are currently facing is how to solve the problem of multiple users operating simultaneously.

#### 5. Yuteng Niu: Summarized and outlined the next steps
I am responsible for drawing the prototype iteration after user testing and part of the front-end code. I am also in charge of organizing and uploading all the group's files, weekly progress, and task allocation to the wiki. Our group's future plan is to focus on one concept that reflects the social and mobile aspects—collaboratively adding travel itineraries by multiple users, which will be implemented using WebSocket. The other parts of the software will be showcased using Figma.
<br>Our group's future plan is to focus on one core feature that reflects the social and mobile concepts, specifically allowing multiple users to collaboratively add travel itineraries. We will implement the 'My Trips,' 'Explore,' and 'Plans' pages using front-end code and enable real-time client responses through server-side push with WebSockets. Due to limited time, we will continue to use Figma to present the other parts of the webpage. For example, we will continue to develop interactive high-fidelity prototypes for the Memo List, Bills and Album features in the future.

###  Feedback from tutors

### Tutors' Feedback

1. **UI adjustments**: The current website's UI needs further improvement. For example, the **font size is still too small** and needs to be increased for better readability.
   
2. **Scenario-based presentation**: In future presentations, it is recommended to showcase the app's features using a **group travel scenario** to better represent the collaborative planning aspect of the platform.

3. **Map navigation simulation**: The **map navigation feature** can be simulated through UI without needing full functionality implementation, as it does not strongly reflect the **social and mobile concepts**. However, the map feature should still emphasize **user location tracking** and **route planning to attractions**, as these elements effectively demonstrate the **mobile concept**.


## 4c. Design Prototype: Tradeshow
### [View Tradeshow Materials](https://github.com/haichaowww/deco3500-team-project/wiki/13%E2%80%90Tradeshow-materials)
### Draft of the presentation
First, our project is a **travel collaboration app** designed for college students. We know that college students' travel needs are different from traditional travelers. Compared with family vacations or business trips, college students pay more attention to **personalized travel experiences** and interactions with friends during the trip.

#### Through our research, we found several key issues:

1. **Changing travel habits**: College students' travel habits have changed. They are more inclined to look for **unique niche attractions** and focus on the experience of travel rather than just visiting traditional popular tourist attractions.

2. **Mobile devices as primary tools**: Mobile devices have become the main tool for college students to plan their travels. However, existing travel applications usually only support personal use and lack **multi-person online collaboration functions**. This means that when they plan a trip with friends, they often need to rely on **social media** or multiple applications to complete these operations.

3. **Importance of social interaction**: Social interaction is crucial for college students. They not only want to get travel advice through **social media**, but also want to stay interactive with friends throughout the trip. Traditional travel applications don’t address this need well.

#### Design Solution：

Based on these research findings, our design solution particularly emphasizes the two core concepts of **Mobile** and **Social**:

- **Mobile Design**: We developed an application that allows users to create, modify, and view travel plans on their **mobile phones anytime, anywhere**.
  
- **Social Interaction**: We designed a **multi-person online editing function**. Users can invite friends to join the same travel plan and collaborate in real-time to modify the itinerary. The system will automatically integrate everyone's needs and generate the **optimal travel route**.

