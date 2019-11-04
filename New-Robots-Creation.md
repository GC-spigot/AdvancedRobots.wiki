## AdvancedRobots Create your own Robots
This addition becomes valid with v1.0.0

***
### Creating Robots

Creating robots is extremely easy, using the basic configuration template provided with default robots.

#### Step 1 - Create a file in /AdvancedRobots/tasks/ folder
To complete this task, you will need to think of a name for your new task. We're going to use 'DiamondMiner'.
Create a 'DiamondMiner.yml' file in <your server folder>/plugins/AdvancedRobots/tasks/

#### Step 2 - Use the base template
```yaml
# Name for this task
taskName: '<name of your task>'
description: '<task description>'
handItem: '<material of item which robot will hold>'
# RGB Colors for armor (https://rgbcolorcode.com/)
armorColor: '<color of robot''s armor>' #e.g.: '255,0,0'
robotName: '<robot''s name, will be displayed on top of robot''s head> '#%playerName% - owners name
script:
  # Work types: [MINING, ATTACK, SELL, FISH]
  workType: '<type>'
  workConfiguration:
    # List of objects to interact with, could be a mob or block materials
    # To add more than one object, use this formatting: 'zombie,skeleton,wither'
    # To allow interaction with all materials, leave this as empty ( '' )
    interactWith: ''
    # damage: 0 #damage dealt to mob
    # replant: true - This setting can be used with farming robots
  # How frequent should this task be activated, in seconds
  frequency: 1
  # Interaction configuration
  interaction:
    # If 'ahead' is set to true, robot will only interact with object in-front of robot
    ahead: true
    # If 'ahead' is set to 'false', then radius will be used
    radiusHandler:
      # Radius size, in blocks, to each side. 5 means 5x5x5 (x, y, z) (125) blocks will be affected
      radiusSize: 5
  resourcesTransformation:
    # Should gained resources, such as mined blocks or drops from mobs, be teleported to robot or drop at original location
    teleportToRobot: true
    # Should hopper detection be activated and move drops to a hopper under robot?
    hopperDetection: true
    # Should drops be automtically sold (disables 2 settings above for drops)
    autoSellDrops: false
```

#### Step 3 - Configure your robot task
Now that you configured your robot, you can just paste (if you haven't yet) the task's configuration into your created file . In my case, the configuration ended up looking like this: https://pastebin.com/raw/0f8sUV0R

#### Step 4 - Restart the server
Just restart the server. If everything was configured correctly, the task will appear in `/ar tasks` list of tasks.