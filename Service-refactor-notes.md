# Word Data service

## What is it?
A service to provide and manipulate letter data through actions and derived state

## State to expose
### Untracked properties:
* letters - [array] array of letters
* letterData - [map] map of letter data, keyed by letter
  * name - [string] name of letter 'a', 'b' etc
  * from - [string] current tray location of the letter ('start', 'good*Letters', 'bad', 'dead')
  * auto - [boolean] letter was auto placed, allows undo when words change
  * count - [int] count of letter occurrence
* pristineLetterData - [map] immutable copy of letterData to use for resets
* wordList - [array] list of all words, currently one set, but may make it swappable
  pulled from predefined arrays for speed (may look at just using txt files later)
* wordData - [map] map built from data on commonly used words, includes ranking and frequency pulled from list of words ranked by appearance in books
* commonList - [array] list of commonly used words, pulled from wordData
* letterSets - [map] (20945 entries) list of alphabetical letter sets that make up words (ex 'bat' would be 'a', 'ab', 'abt'), keyed to arrays of every word that includes that set (smaller sets are larger, ie 'a' has 5330 words while 'abcht' has 1)

### Tracked properties
* isReady - [boolean] value to determine that setup has completed
* good0Letters - [array] tray for first good letter position *pluralized for css convenience
* good1Letters - [array] tray for second good letter position
* good2Letters - [array] tray for third good letter position;
* good3Letters - [array] tray for fourth good letter position;
* good4Letters - [array] tray for fifth good letter position;
* badLetters - [array] matched letters in wrong position
* deadLetters - [array] excluded letters
* startLetters - [array] un-positioned letters (maybe rename?)
* possibleWords - [array] list of possible matches, used for wordFeed to display in UI
* possibleWordsDisplayCount [int] count of possible words to display in UI

### Getters
* totalLetterCount - [int] (cached) total letter count for words in wordlist
* totalWordCount - [int] (cached) total word count in wordlist
* totalCommonLetterCount - [int] (cached) total letter count in common wordlist
* totalCommonWordCount - [int] (cached) total word count in common wordlist
* allLetterData - [array] - copy of data in letter list, may change so we just use letterData directly
* trays (currently lettersPlaced) - [map or set] (currently array) a singular place to reference all of the different letter locations by key, the value will be the array tracked properties (good, bad, dead)
  * values - [array] of values in array
  * 
* trayLetters - [array] letterData sorted by keyboard order, may want to use a direct reference to letterData values
* goodLetterPositions - [object] hash indexed by tray number (0-4) containing letter in position (investigate better way to get this info)
* foundLetters - [array] combined list of letters placed in good or bad trays (find a way to include this from letterData if possible)
* tooManyFoundLetters - [boolean] if more than 5 letters have been selected, there are no words that have more than 5 chars, so we hide any matches and provide a reset button

utility function ideas:
* extractValues(tray[s]) - extract values from any tray[s] (could be used for several existing getters)

# Settings service
## What is it?
Service to house settings and provide access through actions and derived state

## State to expose

### Untracked properties
* keyboards - [object] hash of keyboard types and their properties
  * name - [string] name of keyboard
  * value - [string] value to use as key for lookup
  * order - [string] string of letters in order
  * sequence - [array] number of letters per row
  * values - [array] order string split
* 

### Tracked properties
* useCommon - [boolean] limit set to common words
* sortAlpha - [boolean] sort words alphabetically instead of ranking
* autoExclude - [boolean] exclude letters automatically when there are no words that use them
* showLetterInfo - [boolean] showLetterInfo when a letter is interacted with (behaviors may vary)
* showWordInfo - [boolean] showWordInfo when a word is interacted with (behaviors may vary)
* keyboard - [string] current keyboard layout to use in UI

### Getters
* keyboardTypeOptions - [array] array containing all of the keyboard type options, used for select in settings
* 


# Update cycle
To ensure we are not doing more work than necessary, we need to design an update cycle for handling updates. An update should not possibly trigger additional updates within the same cycle, so we will need to have updates queue up for the next process rather than kicking off additional work.

### State of concern
* possibleWords
* letterData (each individual letter and it's location)
* excludedLetters
* trays (each individual tray inventory)
* tooManyFoundLetters
* foundLetters
* foundWordLetters
* manualExcludedLetters
* deadLetters

### Order of Operations
1. Update is requested (a Letter position change has been requested)


Collect -> Prepare -> Update -> Resolve -> Collect

Collect phase refers to a queue that has a state
UpdateQueue
States:
* active - queue is active and accepting update operations
* processing - queue is active and not accepting update operations
* inactive - queue is inactive and not accepting update operations

Prepare
1. reset any temporary state (like auto excluded letters)

Update
1. process update queue rebuild possible word list with temporary state
