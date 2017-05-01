Create a project.
`react-native init test`

Run in the project folder:
`npm install --save-dev eslint-config-rallycoding`

Create a file: .eslintrc in project folder:
```
{
  "extends": "rallycoding"
}
```
**Probs**  
Passing parameters between parent and child

**State**  
Rules of State  
+ Definition: a plain javascript object used to record and respond to user-triggered events.
+ When we need to update what a component shows, call `this.setState`
+ Only change state with `setState`, do not do `this.staet`
