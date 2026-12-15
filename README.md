# BLOGGER

# https://sites.google.com/view/andieatwork/blogger-nodejs-react

Blogger was originally an app (or rather two) I made for the Odin Project NodeJS course.
It is a simulation of how a blog is supposed to work, only with one (1) blog in existence, which is in control of an admin user. Those users that are not admins can only access the blog by logging in but not make changes other than posting comments.

Functionalities:
- Admin: post entries which start as private until published (just a title and text)
- Admin: publish entries and send an email through Google Cloud to other users describing the new entry
- Admin: edit entries
- Admin: add comments and remove comments from entries
- Users: add comments and remove the comments the current user made
- Users: create a new account
- Everyone: Log out
- Everyone: Log in
- The API returns status codes and messages that the React application handles to display appropriate notifications and feedback, like being automatically logged out after an hour (when the JWT expires)
- Access control: Although unauthorized options are not visible to regular users, the API independently validates permissions. Any unauthorized action returns an error and is never executed.
- For example, using Postman won't get you anywhere without the token you need credentials to get, and then will only let you perform the actions your admin status offers.

Technologies used in NodeJS API:
- .env with database, jwt secret, a lot of google credentials
- Express (no sessions since that is handled by the client)
- CORS
- JWT
- Passport.js
- bcryptjs
- Google Cloud, Google API and OAuth2Client from google-auth-library
- Postgres

Technologies used in React APP
- Stores the JWT and user-related information locally. Although users can modify this information (through LocalStorage if they know how), it does not grant additional permissions, since the API independently validates authentication and authorization on every protected request.
- Importing Sweetalert2
- Route: To manage urls
- Navigate: A client that is not logged in can't enter. A client that is logged in can't go outside (login page, for example) without logging out.
- useState
- useRef
- useEffect
- useNavigate
- useParams
- BrowserRouter, Routes, Route
- Fetch requests
- LocalStorage
- Handling of forms



