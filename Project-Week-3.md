**Week 10 - 25th to 31st May**

**25/05/2020, Monday**

1. I made my Peer teaching presentation and prepared extensively for it. 
2. From the new callback function created, count was being extracted and I was able to get the duckiebot to stop.

**26/05/2020, Tuesday**

1. The peer teaching was completed by noon, feedback I got for my presentation was that I tried doing too much in a small timeframe. I was advised to focus solely on one topic and explain it in depth rather than presenting multiple things. 

**27/05/2020, Wednesday**

1. I teamed up with Aman Singh and Aditya Makesh as we were short on space and resources. We had effective sessions as we tried to move towards completing our proposed projects on time.
2. Subscribed to another topic, darknet_ros/bounding_boxes to access its message "Class". The Class message displayed the label being detected and the idea was to leverage this to differentiate between the labels and get the Duckiebot to move accordingly. Created a separate call back function for this, code for which is below.

self.bounding_boxes = rospy.Subscriber('/darknet_ros/bounding_boxes', BoundingBoxes, self.bb_callback)

 def bb_callback(self, bb):
 global box_class
 box_class = bb.bounding_boxes[0].Class

3. Received an announcement regarding a Project Help session on 28/05/2020

**28/05/2020, Thursday**

1. In the project help session, I was directed to acquire lights (LED's) from Brenton and recreate another dataset with them since it was a part of my learning contract. 
2. I was also advised to implement a state variable to control the duckiebot since setting cmd_vel to zero would be problematic as the duckie would not move again. I had to find a way to call and set duckiebot's speed accordingly.
3. For the inherent lag issue, Brenton suggested Aditya Makesh to get a Wifi router which Aman and I used as well. The lag came down to 2 seconds which was much better than the existing 5-8 second delay.
4. I decided to take some time off this project in order to catch up with pending work on my other subjects.
