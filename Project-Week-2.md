**Week 9 - 18th to 24th May**

**18/05/2020, Monday**

1. My discussion with Brenton made me realize that I might have labeled my images wrong which is why multiple labels were being detected for one class.
2. Checked all my images to ensure they are labeled correctly and retrained the dataset.
3. The detection works properly now.

**19/05/2020, Tuesday**

1. Had my Project Sprint demonstration, took advice as to what needs to be done to stop the Duckiebot once it detects the associated label.
2.  Tried to find a way to set the cmd_vel to zero.

**20/05/2020, Wednesday**

1. Retrained my weights to decrease average loss.
2. Collected Duckietown mats and boards to set up Custom duckietown environment.
3. Changed the upper and lower thresholds in the lane follower code to detect blue tape.
4. 

**21/05/2020, Thursday**

1. Subscribed to darket_ros/found_Object topic to extract ObjectCount. The idea was to check that if the count is more than zero, then the cmd_vel should be set to zero.
2.  Faced an encoder mismatch as I tried to incorporate 2 different message types into the same function. Created a separate callback function to rectify this. Below is the code I added to the lane follower code

self.image_darknet_count = rospy.Subscriber('/darknet_ros/found_object', ObjectCount, self.count_callback)

def  count_callback(self, count_msg):
global no_of_objects 
no_of_objects = count_msg.count

**23/05/2020, Saturday**

1. Started work on my Peer teaching Presentation.
2. I read multiple research papers on ScienceDirect and IEEE regarding techniques used in Traffic light detection. 
3. Picked 4 papers, each using drastically different methods for detecting traffic lights. Names and direct links for the same are below;

 i)  Traffic light detection with color and edge information - https://ieeexplore.ieee.org/document/5234518  
ii)  Traffic light detection considering color saturation with in-vehicle stereo camera -  https://www.jstage.jst.go.jp/article/ipsjjip/24/2/24_349/_pdf 
iii) Trafﬁc Light Recognition Using Deep Learning and Prior Maps for Autonomous Cars -  https://arxiv.org/pdf/1906.11886.pdf
iv)  Rich Feature Hierarchies for Accurate Object Detection and Semantic Segmentation -  https://ieeexplore.ieee.org/document/6909475