Welcome to the AdvancedEnemyAI wiki!

# How to  run example project .

 1.  Buy plugins "Advanced Enemy AI", and download it  , Add to My Library on Fab
 2. Open Epic Game Launcher, Find Library, Refresh Fab Library, Find "AdvancedEnemyAI" Install to Engine
 3. Open Unreal Project, Open Editor -> Plugins, Find "AdvancedEnemyAI" and Enable it.
 4.  Open example map, and run

![image](https://github.com/user-attachments/assets/cc06cea6-42b6-4252-8a5b-66c2d4452c41)

# How to configure AI

## 1、Set Bot Behavior, BP_AIController run behavior trees

![image](https://github.com/user-attachments/assets/ce22b49f-63f4-49e5-b00b-3eeaf75d9465)

The project provides two behavior trees, one for melee and one for ranged.

![image](https://github.com/user-attachments/assets/57a1b729-130e-4052-bbe8-fc0d6009408c)

## 2、Behavior Tree Logic Explained

![image](https://github.com/user-attachments/assets/d1538b03-63fd-4988-926f-98de812a4cf9)

Part 1: AI will patrol at a random location
Part 2: AI finds the target through SerachTarget/UpdateThreat and obtains the token, then chooses to release the skill
Part 3: After releasing the skill, it will find the coordinate point provided by EQS and move to it until the skill release condition is met again

## 3、How to obtain tokens to control AI strength

### 3.1 Find DT_Token, set param data

![image](https://github.com/user-attachments/assets/eaf72662-c4c3-4fb3-85a4-bc23782cba5a)

TokenID: Different types of enemies are set to different token group ids

![image](https://github.com/user-attachments/assets/4fce5c0b-ed87-44f0-bf3f-2ad761bff8de)

MaxToken: MaxToken shared by all AI under TokenID
GetTokenMaxEnemyCount: How many AIs can obtain tokens at the same time?

### 3.2 How to get Token 

Each enemy gets a threat level according to the algorithm, and gets a token based on the threat level.

![image](https://github.com/user-attachments/assets/a7300fec-20bf-4ce4-86f9-1b8a4b31bf86)


# How to add character ability 

document : https://github.com/vimhe/AdvancedAbilitySystem/wiki

# How to add one projectile.

document : https://github.com/vimhe/ProjectileSystem/wiki

# Blueprint Description

* Assets: Character,Animation,Material
* Blueprints: PlayerCharacter, GameMode , GameplayAbility, Animation Montage,Projectile
* Config: Character,Projectile
* Input : Input Actions
* Map: Test Map

[Youtube](https://youtu.be/-RUW3hwXDwU)