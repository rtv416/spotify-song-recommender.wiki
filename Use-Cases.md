

### Use Case 1: User Login
**Actors**: User

**Preconditions**:
- User has a Spotify account.
- User has the app installed and running.

**Basic Flow**:
1. User opens the app.
2. User selects the "Login" option.
3. System prompts the user to log in using their Spotify credentials.
4. User enters Spotify credentials and submits.
5. System verifies the credentials with Spotify API.
6. Upon successful authentication, user is redirected to the dashboard.

**Postconditions**:
- User is logged in and has access to the dashboard.

**Alternate Flows**:
- If authentication fails, the system displays an error message and prompts the user to try again.

### Use Case 2: View Dashboard
**Actors**: User

**Preconditions**:
- User is logged in.

**Basic Flow**:
1. User is redirected to the dashboard after logging in.
2. System displays the user's recent activities, playlists, and top tracks.

**Postconditions**:
- User views the dashboard with personalized information.

### Use Case 3: Song-Based Recommendation
**Actors**: User

**Preconditions**:
- User is logged in.
- User is on the dashboard or recommendation screen.

**Basic Flow**:
1. User selects the "Enter Song" option.
2. User enters a song name or selects from their playlist.
3. System fetches song details using Spotify API.
4. System generates recommendations based on the artist, key, tempo, and genre.
5. System displays a list of recommended songs to the user.

**Postconditions**:
- User receives song recommendations based on the entered song.

**Alternate Flows**:
- If the song is not found, the system displays an error message and prompts the user to try again.

### Use Case 4: Update User Preferences
**Actors**: User

**Preconditions**:
- User is logged in.
- User is on the dashboard or preferences screen.

**Basic Flow**:
1. User navigates to the "Preferences" section.
2. User updates their preferences (e.g., favorite genres, preferred tempos, etc.).
3. User submits the updated preferences.
4. System saves the preferences in the MySQL database.

**Postconditions**:
- User's preferences are updated and stored.

### Use Case 5: View and Edit Playlists
**Actors**: User

**Preconditions**:
- User is logged in.

**Basic Flow**:
1. User navigates to the "Playlists" section.
2. User views their existing playlists.
3. User selects a playlist to edit.
4. User can add or remove songs from the playlist.
5. User saves the changes.
6. System updates the playlist in Spotify.

**Postconditions**:
- User's playlist is updated.

**Alternate Flows**:
- If there is an error updating the playlist, the system displays an error message.

### Use Case 6: Log Out
**Actors**: User

**Preconditions**:
- User is logged in.

**Basic Flow**:
1. User selects the "Log Out" option.
2. System logs the user out and redirects to the login screen.

**Postconditions**:
- User is logged out and returned to the login screen.

### Use Case 7: View Recommended Songs
**Actors**: User

**Preconditions**:
- User is logged in.
- User has received song recommendations.

**Basic Flow**:
1. User navigates to the "Recommendations" section.
2. System displays a list of recommended songs based on previous interactions.
3. User can play, add to playlist, or like a recommended song.

**Postconditions**:
- User interacts with the recommended songs.

### Use Case 8: Retrieve User's Spotify Data
**Actors**: System

**Preconditions**:
- User is logged in.

**Basic Flow**:
1. System makes a request to the Spotify API to retrieve user data (e.g., playlists, top tracks).
2. System updates the user's dashboard with the retrieved data.

**Postconditions**:
- User's dashboard is updated with the latest Spotify data.

These use cases cover the primary interactions and functionalities for your Spotify recommendation project. Each use case ensures that the user can perform essential tasks such as logging in, receiving recommendations, and managing preferences.