Sure! Below is the complete information in Markdown format, suitable for your GitHub wiki.

---

# ER1

## Step-by-Step Guide to Creating and Populating Tables

### User Table

**SQL Code to Create User Table:**
```sql
CREATE TABLE User (
  user_id INT AUTO_INCREMENT PRIMARY KEY,
  username VARCHAR(50) NOT NULL UNIQUE,
  password VARCHAR(255) NOT NULL,
  name VARCHAR(100),
  email VARCHAR(100) UNIQUE
);
```

**Explanation:**
- `CREATE TABLE User` tells the database to create a new table named `User`.
- `user_id INT AUTO_INCREMENT PRIMARY KEY`:
  - `user_id` is a column that stores a unique number for each user.
  - `INT` means it stores integers (whole numbers).
  - `AUTO_INCREMENT` automatically increases the number for each new user.
  - `PRIMARY KEY` makes `user_id` the unique identifier for each row in the table.
- `username VARCHAR(50) NOT NULL UNIQUE`:
  - `username` stores the user's login name.
  - `VARCHAR(50)` means it can store up to 50 characters.
  - `NOT NULL` means this field cannot be empty.
  - `UNIQUE` ensures that no two users can have the same username.
- `password VARCHAR(255) NOT NULL`:
  - `password` stores the user's password.
  - `VARCHAR(255)` means it can store up to 255 characters.
  - `NOT NULL` means this field cannot be empty.
- `name VARCHAR(100)`:
  - `name` stores the user's real name.
  - `VARCHAR(100)` means it can store up to 100 characters.
- `email VARCHAR(100) UNIQUE`:
  - `email` stores the user's email address.
  - `VARCHAR(100)` means it can store up to 100 characters.
  - `UNIQUE` ensures that no two users can have the same email.

### Playlist Table

**SQL Code to Create Playlist Table:**
```sql
CREATE TABLE Playlist (
  playlist_id INT AUTO_INCREMENT PRIMARY KEY,
  user_id INT,
  playlist_name VARCHAR(100),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (user_id) REFERENCES User(user_id)
);
```

**Explanation:**
- `CREATE TABLE Playlist` tells the database to create a new table named `Playlist`.
- `playlist_id INT AUTO_INCREMENT PRIMARY KEY`:
  - `playlist_id` is a column that stores a unique number for each playlist.
  - `INT` means it stores integers.
  - `AUTO_INCREMENT` automatically increases the number for each new playlist.
  - `PRIMARY KEY` makes `playlist_id` the unique identifier for each row in the table.
- `user_id INT`:
  - `user_id` stores the ID of the user who created the playlist.
  - `INT` means it stores integers.
- `playlist_name VARCHAR(100)`:
  - `playlist_name` stores the name of the playlist.
  - `VARCHAR(100)` means it can store up to 100 characters.
- `created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP`:
  - `created_at` stores the date and time when the playlist was created.
  - `TIMESTAMP` means it stores date and time.
  - `DEFAULT CURRENT_TIMESTAMP` sets the default value to the current date and time when a new playlist is created.
- `FOREIGN KEY (user_id) REFERENCES User(user_id)`:
  - This creates a link between the `user_id` in the `Playlist` table and the `user_id` in the `User` table.
  - `FOREIGN KEY` ensures that `user_id` in the `Playlist` table matches an existing `user_id` in the `User` table.

### Artist Table

**SQL Code to Create Artist Table:**
```sql
CREATE TABLE Artist (
  artist_id INT AUTO_INCREMENT PRIMARY KEY,
  artist_name VARCHAR(100),
  genre VARCHAR(50)
);
```

**Explanation:**
- `CREATE TABLE Artist` tells the database to create a new table named `Artist`.
- `artist_id INT AUTO_INCREMENT PRIMARY KEY`:
  - `artist_id` is a column that stores a unique number for each artist.
  - `INT` means it stores integers.
  - `AUTO_INCREMENT` automatically increases the number for each new artist.
  - `PRIMARY KEY` makes `artist_id` the unique identifier for each row in the table.
- `artist_name VARCHAR(100)`:
  - `artist_name` stores the name of the artist.
  - `VARCHAR(100)` means it can store up to 100 characters.
- `genre VARCHAR(50)`:
  - `genre` stores the type of music the artist creates.
  - `VARCHAR(50)` means it can store up to 50 characters.

### Song Table

**SQL Code to Create Song Table:**
```sql
CREATE TABLE Song (
  song_id INT AUTO_INCREMENT PRIMARY KEY,
  artist_id INT,
  song_name VARCHAR(100),
  album_name VARCHAR(100),
  tempo INT,
  key VARCHAR(10),
  genre VARCHAR(50),
  FOREIGN KEY (artist_id) REFERENCES Artist(artist_id)
);
```

**Explanation:**
- `CREATE TABLE Song` tells the database to create a new table named `Song`.
- `song_id INT AUTO_INCREMENT PRIMARY KEY`:
  - `song_id` is a column that stores a unique number for each song.
  - `INT` means it stores integers.
  - `AUTO_INCREMENT` automatically increases the number for each new song.
  - `PRIMARY KEY` makes `song_id` the unique identifier for each row in the table.
- `artist_id INT`:
  - `artist_id` stores the ID of the artist who made the song.
  - `INT` means it stores integers.
- `song_name VARCHAR(100)`:
  - `song_name` stores the name of the song.
  - `VARCHAR(100)` means it can store up to 100 characters.
- `album_name VARCHAR(100)`:
  - `album_name` stores the name of the album the song is from.
  - `VARCHAR(100)` means it can store up to 100 characters.
- `tempo INT`:
  - `tempo` stores the speed of the song in beats per minute.
  - `INT` means it stores integers.
- `key VARCHAR(10)`:
  - `key` stores the musical key of the song.
  - `VARCHAR(10)` means it can store up to 10 characters.
- `genre VARCHAR(50)`:
  - `genre` stores the type of music the song is.
  - `VARCHAR(50)` means it can store up to 50 characters.
- `FOREIGN KEY (artist_id) REFERENCES Artist(artist_id)`:
  - This creates a link between the `artist_id` in the `Song` table and the `artist_id` in the `Artist` table.
  - `FOREIGN KEY` ensures that `artist_id` in the `Song` table matches an existing `artist_id` in the `Artist` table.

### PlaylistSong Table

**SQL Code to Create PlaylistSong Table:**
```sql
CREATE TABLE PlaylistSong (
  playlist_id INT,
  song_id INT,
  PRIMARY KEY (playlist_id, song_id),
  FOREIGN KEY (playlist_id) REFERENCES Playlist(playlist_id),
  FOREIGN KEY (song_id) REFERENCES Song(song_id)
);
```

**Explanation:**
- `CREATE TABLE PlaylistSong` tells the database to create a new table named `PlaylistSong`.
- `playlist_id INT`:
  - `playlist_id` stores the ID of the playlist.
  - `INT` means it stores integers.
- `song_id INT`:
  - `song_id` stores the ID of the song.
  - `INT` means it stores integers.
- `PRIMARY KEY (playlist_id, song_id)`:
  - This sets a composite primary key using both `playlist_id` and `song_id`, ensuring that each combination of `playlist_id` and `song_id` is unique.
- `FOREIGN KEY (playlist_id) REFERENCES Playlist(playlist_id)`:
  - This creates a link between the `playlist_id` in the `PlaylistSong` table and the `playlist_id` in the `Playlist` table.
  - `FOREIGN KEY` ensures that `playlist_id` in the `PlaylistSong` table matches an existing `playlist_id` in the `Playlist` table.
- `FOREIGN KEY (song_id) REFERENCES Song(song_id)`:
  - This creates a link between the `song_id` in the `PlaylistSong` table and the `song_id` in the `Song` table.
  - `FOREIGN KEY` ensures that `song_id` in the `PlaylistSong` table matches an existing `song_id` in the `Song` table.

## Example Tables with Sample Data

### User Table

| user_id | username  | password          | name         | email               |
|---------|-----------|-------------------|--------------|---------------------|
| 1       | johndoe   | johndoe123        | John Doe     | johndoe@example.com |
| 2       | janedoe   | janedoe456        | Jane Doe     | janedoe@example.com |
| 3       | bobsmith  | bobsmith789       | Bob Smith    | bobsmith@example.com|

### Playlist Table

| playlist_id | user_id | playlist_name    | created_at         |
|-------------|---------|------------------|--------------------|
| 1           | 1       | John's Playlist  | 2023-01-01 10:00:00|
| 2           | 2       | Jane's Playlist  | 202

3-01-02 12:00:00|
| 3           | 3       | Bob's Playlist   | 2023-01-03 14:00:00|

### Artist Table

| artist_id | artist_name     | genre         |
|-----------|-----------------|---------------|
| 1         | The Beatles     | Rock          |
| 2         | Taylor Swift    | Pop           |
| 3         | Miles Davis     | Jazz          |

### Song Table

| song_id | artist_id | song_name               | album_name          | tempo | key  | genre  |
|---------|-----------|-------------------------|---------------------|-------|------|--------|
| 1       | 1         | Hey Jude                | Hey Jude            | 72    | C    | Rock   |
| 2       | 2         | Shake It Off            | 1989                | 160   | G    | Pop    |
| 3       | 3         | So What                 | Kind of Blue        | 138   | D    | Jazz   |

### PlaylistSong Table

| playlist_id | song_id |
|-------------|---------|
| 1           | 1       |
| 1           | 2       |
| 2           | 2       |
| 2           | 3       |
| 3           | 1       |
| 3           | 3       |
