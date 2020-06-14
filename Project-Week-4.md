**Week 11 - 1st to 7th June**

**02/06/2020, Tuesday**

1. Tried configuring the Duckietown lights using Arduino UNO. I found a package online called "FastLED" and wrote a simple for loop to call individual lights by setting RGB values.
2. I then created another dataset using these lights and began training.

**04/06/2020, Thursday**

1. I faced multiple issues during training since I had a pretty large dataset(156 images). The dataset could not be uploaded to git due to its size and I tried manually pushing and committing each image. This did not work either.
2. I took Aditya Makesh's help for this and he recommended downloading a git support system. I downloaded Git lfs and was able to complete my training. 

**05/06/2020, Friday**

1. The weights were trained well and the lights are being detected with high accuracy. Started working on creating a state variable.
2. Experimented with the cmd_vel to set different values for Duckiebot's speed based on the label being detected.
3. I was able to figure out the state variable, and hard-coded for each individual label. Code for one label is below;

if box_class == "Red Light":
	    cmd_vel = Twist()
	    cmd_vel.linear.x = 0
	    cmd_vel.angular.z = 0
	    self.cmd_vel_pub.publish(cmd_vel)
	    print(cmd_vel)

**06/06/2020, Saturday**

1. The lights are configured and remotely controllable. The duckiebot is able to correctly identify state of each traffic light. This completes my Credit and distinction criteria of my project.
