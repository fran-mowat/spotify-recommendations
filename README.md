# Spotify Music Discovery App
A Python and Flask web application that uses the Spotify Web API to explore music through playlist analysis and genre-based discovery.

Originally developed as an A-level Computer Science project, the application demonstrates API integration, data processing and dynamic web pages. It includes a playlist analyser that displays information about a Spotify playlist and suggests additional tracks, as well as a genre discovery feature that searches for music in selected genres.

## Live Demo
A live demo is not currently available because the application's Spotify API access is subject to Spotify's updated Development Mode requirements.

The original project walkthrough is available here:
[Watch the project walkthrough](https://youtu.be/RsIB7ZJ0Lgg)

## Features
- **Playlist Analysis:** Enter a Spotify playlist link to view information including its name, owner, track count, average track duration, most common genre and most common release decade.
- **Track Discovery:** Displays additional tracks selected from albums represented in the submitted playlist.
- **Genre Discovery:** Explore tracks by selecting from a range of music genres.

## Technologies
- Python
- Flask
- Spotify Web API
- HTML
- CSS
- JavaScript

## Getting Started
Clone the repository:

```bash
git clone https://github.com/fran-mowat/spotify-recommendations.git
```

Navigate into the project folder:

```bash
cd spotify-recommendations
```

Install the dependencies:

```bash
pip install -r requirements.txt
```

Create a `.env` file in the project root and add your Spotify Developer credentials:

```env
CLIENT_ID=your_spotify_client_id
CLIENT_SECRET=your_spotify_client_secret
```

Run the application:

```bash
python main.py
```

Open the local address shown in the terminal in your browser.