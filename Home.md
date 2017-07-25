# Newlife scene framework fan documentation

## Defining terms

### Languages:
* [Yaml](https://en.wikipedia.org/wiki/YAML)
* [Apache Velocity](https://velocity.apache.org/engine/1.7/user-guide.html)

### Types of member functions:
* **Actions**
  * These are functions that don't return any value, but are used to change the state of the object, such as by increasing alcohol or arousal of a character.
* **Getters**
  * These functions return human-readable data from the object, such as the hair or skin color of a character.
* **Conditions**
  * These functions are used to get conditional information to control the flow of scenes. They return `true` or `false` -- think of this like them saying "yes" and "no".  Examples include checking whether a character is drunk.
* **Metadata**
  * These are used for getting data about the object, such as the `id` used to uniquely identify the object.
* **Unknown**
  * These still largely undocumented


