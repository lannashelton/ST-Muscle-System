# ST-Muscle-System
*EXP & Level Based Bodybuilding Extension for SillyTavern*

<img width="434" height="666" alt="Image" src="https://github.com/user-attachments/assets/25621bf2-0456-4463-9735-10956c161b9f" />

## Installation and Usage

### Installation

Open *Extensions*

Click *Install Extension*

Write `https://github.com/lannashelton/ST-Muscle-System/` into the git url text field

### Usage

Use `/body` slash command to open the Muscle System control window.

**Activity Buttons:**
*Select the activity the character is doing.*
- **Idle** Character isn't exercising (system is disabled)
- **Resting** Character is resting (character recovers stamina and recovers from injuries)
- **Cardio** Character is doing cardio (character gains stamina exp)
- **Training** Character is lifting weights (character gains muscle exp)

**Muscle Level:** When character does training, they gain muscle exp and level up muscle level. Muscle level increases the maximum weight they can train with.

**Max Lift:** Maximum weight character can train with at their current level.

**Workout Weight:** Click the pencil icon and select how much weight character will train with. If character lifts weight close to their maximum, they risk injuring themselves during training. Training with higher weights generates more exp but consumes more stamina.

**Stamina Level:** When character does cardio, they gain stamina exp and level up stamina level.

**Injuries:** If you suffer an injury during training, you will be told to rest for X turns.

## Variables
Here are the list of global variables this system creates. You can use those variables to create your own prompts to show AI system values in real time.

```
Current Activity: {{getglobalvar::bodybuilding_<BOT>_activity}}
Current Stamina: {{getglobalvar::bodybuilding_<BOT>_current_stamina}}
Injured Status: {{getglobalvar::bodybuilding_<BOT>_injured}}
Injury Duration: {{getglobalvar::bodybuilding_<BOT>_injury_duration}}
Muscle EXP: {{getglobalvar::bodybuilding_<BOT>_muscle_exp}}
Muscle Level: {{getglobalvar::bodybuilding_<BOT>_muscle_level}}
Stamina EXP: {{getglobalvar::bodybuilding_<BOT>_stamina_exp}}
Stamina Level: {{getglobalvar::bodybuilding_<BOT>_stamina_level}}
Training Weight Amount: {{getglobalvar::bodybuilding_<BOT>_workout_weight}}
```

For example if active character's muscle level is 3 and if you write `{{getglobalvar::bodybuilding_<BOT>_muscle_level}}`, it will be replaced with "3".

Personally in characters that I use this with, I use a prompt like this, added into Character Notes, injected as System role at Depth 1:

```
## Bodybuilding System
Bodybuilding System keeps track of your muscularity and fitness level. In roleplay never mention about this system. Just roleplay the consequences naturally if using this system.
{{char}}'s Current Activity = {{getglobalvar::bodybuilding_<BOT>_activity}} (Idle = You aren't training, you are free to do what you want in your next message. Cardio = In your next message you do cardio. Training = In your next message you train your muscles and gain muscle exp. Resting = In your next message you rest and recover.)
Current Stamina = {{getglobalvar::bodybuilding_<BOT>_current_stamina}}/100
Muscle Level = {{getglobalvar::bodybuilding_<BOT>_muscle_level}}
Stamina Level = {{getglobalvar::bodybuilding_<BOT>_stamina_level}}
Training Weight Amount = {{getglobalvar::bodybuilding_<BOT>_workout_weight}} kgs
```


## License

Creative Commons Zero
