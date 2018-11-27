## Client Documentation

- [Technology Selection Process](#technology-selection-process)
- [Set Up](#set-up)
- [Running the Application](#running-the-application)
- [Code](#code)
  * [Organization](#organization)
  * [Navigation](#navigation)
  * [Pulling Data from Server](#pulling-data-from-server)
  * [Updating the Database](#updating-the-database)
- [Some Helpful Links](#some-helpful-links)

### Technology Selection Process

- **Language:** [TypeScript](https://www.typescriptlang.org/), a superset of JavaScript, since we implemented the frontend using React and most members on the team were already familiar with it.
- **Frameworks/Libraries:** 
  * [React](https://projects.spring.io/spring-boot/): An efficient, component-based library which would automatically update views based on changing data.
  * [Blueprint.js](https://blueprintjs.com): Helped us build a professional, aesthetic interface. 
  * [Yarn](https://yarnpkg.com/en/): Packaged our code and increased development speed when testing in only the frontend.

### Set Up
- Clone from the [CSCI 401 Project Platform Github repository](https://github.com/joanhong/csci401-project). 
- Install yarn using [Homebrew](https://brew.sh/): `brew install yarn`
- Use `yarn` to install the necessary dependencies.
- Open the **client** folder in an IDE (we recommend [Visual Studio Code](https://code.visualstudio.com/))

### Running the Application
- In a separate tab in Terminal, run the client with `yarn start`
- Navigate to localhost:3000 in your browser

### Code
src/

#### Organization

The **client/src/** folder is split further into components and scenes, modeled off of [this article](https://medium.com/@alexmngn/how-to-better-organize-your-react-applications-2fd3ea1920f1).

- **Components**:
  * Place any reusable React components here so that they will be accessible from any scene.
  * Since each user type had such different functionality, this folder was not ultimately used.
- **Scenes**: Organizes by feature, in our case, by user type and then by page.

#### Navigation
- In each user type folder is a **[UserType]Navigation.tsx** file which contains the React component for the navigation bar. It uses Routes and a BrowserRouter from react-router-dom to handle navigation.
- The **index.tsx** is the highest-level React component for each page, and is mapped to by each **[UserType]Navigation.tsx** component in the import statements. For example:
```javascript
import ProjectProposal from './ProjectProposal/index';
```
- In the `render()` function, use LinkContainers from react-router-bootstrap and Routes wrapped within a `<BrowserRouter>` (see [client/src/scenes/stakeholder/StakeholderNavigation.tsx](https://github.com/joanhong/csci401-project/blob/master/client/src/scenes/stakeholder/StakeholderNavigation.tsx) for an example)

#### Sending GET/POST requests to the java server
Examples:
```
const response = await fetchServer('/projects/email-assignments', 'POST', { 
      'year': this.state.editYear, 
      'semester': this.state.editSemester
    });
    if (response.ok) {
      MainToast.show({
        message: 'Projects assignments were successfully emailed to students.',
        intent: 'success',
        icon: 'tick',
      });
    } else {
      MainToast.show({
        message: 'Could not email projects.',
        intent: 'danger',
        icon: 'error',
      });
    }
```

```
const response = await fetchServer(`/projects/stakeholder/${getUserEmail()}`, 'GET');

        if (response.ok) {
            const data = await response.json();

            this.setState({
                projects: data,
                isLoading: false
            });
        }
```
### Some Helpful Links
- [Fetch Requests to pull data from REST API](https://facebook.github.io/react-native/docs/network.html)
- [Intro to React Tutorial](https://reactjs.org/tutorial/tutorial.html)