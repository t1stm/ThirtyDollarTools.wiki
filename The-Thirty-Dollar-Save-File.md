# Starting off

You have created something on the Thirty Dollar Website and want to save it. You head to the bottom of the page and click on the `Save` or `Save As` buttons, and get a text file containing the save. Out of curiosity you open it with Notepad or any other kind of text editor and see [this.](https://github.com/t1stm/ThirtyDollarTools/blob/master/ThirtyDollarDebugApp/Included%20Sequences/(t1stm)%20dk64-bonus-barrel.%F0%9F%97%BF)

```ruby
!speed@177|!speed@4@x|!volume@100|!divider
|_pause=4|!divider
|!bg@#ef3325,1|!target@2|!divider
|adofaikick|!combine|hammer|!combine|adofaicymbal|!combine|ride2|!combine|🎸@1|!combine|mariopaint_flower@1|!combine|mariopaint_luigi@-19%22.5|!combine|mariopaint_luigi@-16%22.5|mariopaint_flower@0|mariopaint_flower@1|!cut|mariopaint_flower@3|mariopaint_flower@1|_pause=2|_pause|!jump@2|!divider
|adofaikick|!combine|hammer|!combine|adofaicymbal|!combine|ride2|!combine|🎸@1|!combine|mariopaint_flower@13|!combine|mariopaint_luigi@-17%22.5|!combine|mariopaint_luigi@-14%22.5|_pause|mariopaint_flower@11|_pause|mariopaint_flower@8|_pause|mariopaint_flower@5|_pause|mariopaint_flower@1|_pause|hammer|!combine|🎸@-1|_pause|hammer|!combine|🎸@-2|!combine|mariopaint_luigi@-17%22.5|!combine|mariopaint_luigi@-14%22.5|!combine|mariopaint_flower@1|_pause|!speed@2@x|hammer|!combine|🎸@-3|mariopaint_flower@3|mariopaint_flower@4|mariopaint_flower@5|!speed@0.5@x|!divider
```

## Explanation

The _"code"_ you just saw is a snippet of my first serious TDW cover without any custom formatting. This wiki page will explain everything that the Thirty Dollar Website can read, and play. I'll use this snippet to explain everything down below, so if you ever wonder what something came from, it's from the snippet above.

# The Main Content

In the Thirty Dollar Website there are two types of _"events"_ which it can process. The website defines them as:
- Sound
- Action

These events also have special values after them that change their behavior. In the Thirty Dollar Website Save Format, all events are separated with the pipe: `|` symbol. 

## Additional values.
Almost every sound / action in the Thirty Dollar Website has unique values that are saved alongside it. The event and the value are separated with the `@` character: `sound@1`

I'll now explain in detail the two types of events and their parameters.

# The Sound Event

As its name suggests, this event plays a sound on the Thirty Dollar Website. The Thirty Dollar Website uses a JSON file to store the information about the sounds it has. The file can be found here: [Thirty Dollar Website Sounds JSON](https://thirtydollar.website/sounds.json). Any change in this JSON file will be immediately reflected in the website, when its cache expires. I'll now show an edited snippet of the JSON file from 28th April 2024:
```json
[
    { "id": "_pause", "img": "empty", "name": "Silence", "source": "", "tags": ["note", "percussion"] },
    { "id": "boom", "name": "Vine Boom", "source": "", "tags": ["percussion"] },
    { "id": "bruh", "name": "Bruh Sound Effect #2", "source": "" },
    { "id": "bong", "name": "Bong", "source": "Taco Bell", "tags": ["note"] },
    { "id": "skeleton", "emoji": "💀", "name": "Skeleton", "source": "Minecraft" },
    { "id": "clap", "emoji": "👏", "name": "Reverb Clap", "source": "Rhythm Doctor", "tags": ["percussion"] },
    { "id": "dog", "emoji": "🐶", "name": "what the dog doin", "source": "TonyBakerComedy" },
    { "id": "cave", "emoji": "👽", "name": "Cave Noise", "source": "Minecraft" },
    { "id": "dodgeball", "name": "Dodgeball", "source": "", "tags": ["percussion"] },
    { "id": "whipcrack", "name": "Whip Crack", "source": "", "tags": ["percussion"] },
    { "id": "boowomp", "name": "Boowomp", "source": "SpongeBob SquarePants" },
    { "id": "taiko_don", "name": "Don", "source": "Taiko no Tatsujin", "tags": ["percussion"] },
    { "id": "taiko_ka", "name": "Ka", "source": "Taiko no Tatsujin", "tags": ["percussion"] },
    { "id": "puyo", "name": "Puyo", "source": "Puyo Puyo", "tags": ["note"] },
    { "id": "robtopphone", "name": "Xylophone", "source": "", "tags": ["note"] },
    { "id": "waterphone", "emoji": "🎻", "name": "Waterphone", "source": "Hell's Kitchen" },
    { "id": "slapbass", "emoji": "🎸", "name": "Slap Bass", "source": "", "tags": ["note"] },
    { "id": "dimrainsynth", "name": "Synth", "source": "", "tags": ["note"] },
    { "id": "hoenn", "name": "Hoenn Trumpet", "source": "Pokémon", "tags": ["note"] },
    { "id": "zunpet", "emoji": "🎺", "name": "ZUNpet", "source": "Touhou", "tags": ["note"] },
]
```
In the JSON file you can see two fields, which are important for the save format. The "id" and "emoji". In the save format, sounds with emojis are stored using their designated emoji: `|🎸|`. You can also notice that some sounds don't have an emoji representing them. In that case they are stored in the save file with their id: `|mariopaint_flower|`

## Sound Values

### The `@` value
In the snippet above you can see many sounds like this one: `|🎸@-1|`
For all sounds the `@` value represents the pitch up/down. The pitch up / down percent is calculated with this formula: `(value / 12)^2`.

### The `%` value
Following the `@` value you can also see some sounds like this one too: `|mariopaint_luigi@-14%22.5|`
The % value here represents the sound's individual volume. When played, the sounds takes in the global volume and multiplies it by its volume / 100.

### The `=` value
A sound can also have `=` as a value which looks like this: `|_pause=4|`. When this value is set, the sound is repeated as many times as specified.

## Behavior
A sound event always takes up one beat unless if it's followed by a `|!combine|` action. When a `|!combine|` action is used the sound doesn't increment the placement timer and the next sound is played at the same time.

# The Action Event
If you're reading this, I'll add this section later.