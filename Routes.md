# River Runners API Routes

*All Routes Describe API fetches to be utilized by a React/Redux framework*

### Splash and Login
| Method    | URL                  | Description                                               |
| :---      | :---                 | :---                                                      | 
| **GET**   | `/`                  | Creates the Splash Page                                   |
| **GET**   | `/login`             | Creates the Log In Form Component                         |
| **POST**  | `/login`             | Submits Log In Form                                       |

### Users
| Method    | URL                  | Description                                               |
| :---      | :---                 | :---                                                      |
| **GET**   | `/users`             | Populates Users 
| **GET**   | `/users/signup`      | Creates Sign Up Form                                      |
| **POST**  | `/users`             | Submits Sign Up Form                                      |
| **GET**   | `/users/:id`         | Populates Single User                                     |
| **GET**   | `/users/:id/settings`| Creates User's Settings Form                              |
| **PATCH** | `/users/:id`         | Submits User's Settings Form                              |
| **DELETE**| `/users/:id`         | Destroys User                                             |

### Rivers
| Method    | URL                  | Description                                               |
| :---      | :---                 | :---                                                      | 
| **GET**   | `/rivers`            | Populates Rivers                                          |
| **GET**   | `/rivers/:id`        | Populates Single River                                    |

### Trips
| Method    | URL                  | Description                                               |
| :---      | :---                 | :---                                                      | 
| **GET**   | `/trips`             | Populates Trips                                           |
| **GET**   | `/trips/:id`         | Populates Single Trip                                     |
| **GET**   | `/trips/create`      | Creates Trip Creation Form                                |
| **POST**  | `/trips`             | Submits Trip Creation Form                                |
| **GET**   | `/trips/:id/details` | Creates Trip Details Form                                 |
| **PUT**   | `/trips/:id`         | Submits Trip Details Form                                 |