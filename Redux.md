Undestanding Redux

* What is Redux?
  * A state managet system for cross-component or app-wite state
  * State: Data wich, when changed, should affect the UI e.g: useState or useRedurecer
  * What is cross-component & app-wide state?
    - Local State: state belongs to a single component
    - Cross-component state: State affecting multiple components. requires prop drilling.
    - App-wide state: state affecting the entire app, prop drilling
* Redux Badics & Using Redux with react
* Working with redux Toolkit

![React context manages multi-component state](https://github.com/RychardGutierrez/course-react-maxi/assets/59939891/75aec9cc-2f3c-48b2-bdfc-38d47650c18d)


***

![What is cross-component & app-wide state](https://github.com/RychardGutierrez/course-react-maxi/assets/59939891/1189c701-dc6d-4a1c-a7ab-3f9d8c76f18b)


### React context has some potential disadvantages
* Complex setup & management and potential issues deeply nested providers
* In more complex app, using react context can lead to deeply nested or "fat" - content provider components
![deeply nested providers](https://github.com/RychardGutierrez/course-react-maxi/assets/59939891/e463fa74-eef6-412d-9770-3db2c241d7d1)

* Performance
  * Potential problem High-frequncy changes
* React context is not optimized for high-frequncy state changes


***

### How work redux?

Core Redux Concepts:
* Reduce funciont: Mutates data in state
  * Reducer functions are a general concept
* Central data (state) store
* Components
* Actions
  * Dispath
  * Forwarded to reducer function


![Core redux diagraman](https://github.com/RychardGutierrez/course-react-maxi/assets/59939891/27786574-6932-4480-8bac-dfe5428e3713)


***

### The reducer function
![reducer](https://github.com/RychardGutierrez/course-react-maxi/assets/59939891/4b1c51de-ee43-4604-a258-076a67e4f848)





