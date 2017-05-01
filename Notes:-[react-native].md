```
# 1. create a project:  
react-native init SimpleApp
cd SimpleApp

# Install the latest version of react-navigation from npm
npm install --save react-navigation


# 2. install eslint config:  
npm install --save-dev eslint-config-rallycoding

# 3. tell Atom to use eslint:  
cat > .eslintrc
{
  "rules": {
    "arrow-body-style": [0, "as-needed"],
    "react/self-closing-comp": 1,
    "no-unused-vars": [1, { "vars": "all", "args": "after-used" }],
    "no-multiple-empty-lines": [1, {"max": 5, "maxEOF": 0}]
  },
  "extends": "rallycoding"
}
# control+D

# Run the new app  
react-native run-android # or:
react-native run-ios
```
**Reload emulator on Mac**  
Android emulator: R+R(two times R) for  
iOS Simulator: Command⌘ + M  

**Developers options on Mac:**  
Command⌘ + D iPhone Simulator
Command⌘ + M Android emulator


**Probs**  
Passing parameters between parent and child

**State**  
Rules of State  
+ Definition: a plain javascript object used to record and respond to user-triggered events.
+ When we need to update what a component shows, call `this.setState`
+ Only change state with `setState`, do not do `this.staet`