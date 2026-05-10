#REACT
### Exercise 1: 
- [Click Here to Enter CodeSandbox](https://codesandbox.io/)
- Instructions to create app: In the browser, type react.new and hit Enter 
```
import { useEffect, useState } from "react";

export default function App() {
  const [advice, setAdvice] = useState("");
  const [count, setCount] = useState(0);

  async function getAdvice() {
    const response = await fetch("https://api.adviceslip.com/advice");
    const data = await response.json();

    setAdvice(data.slip.advice);
    setCount((c) => c + 1);
  }

  useEffect(function () {
    getAdvice();
  }, []);

  return (
    <div>
      <h1>{advice}</h1>
      <button onClick={getAdvice}>Get advice</button>
      <Message count={count} />
    </div>
  );
}

function Message(props) {
  return (
    <p>
      You have been getting advice <strong>{props.count}</strong> times
    </p>
  );
}

```

### Built an Anime Recommendation App (run in codesandbox)
```
import { useEffect, useState } from "react";

export default function App() {
  const [anime, setAnime] = useState(null);
  const [AnimeRecommendationCount, setAnimeRecommendationCount] = useState(0);

  async function getRandomAnimeRecommendation() {
    const response = await fetch("https://api.jikan.moe/v4/random/anime");
    const animeData = await response.json();

    setAnime(animeData.data);
    setAnimeRecommendationCount((c) => c + 1);
  }

  useEffect(function () {
    getRandomAnimeRecommendation();
  }, []);

  return (
    <div>
      <h1>Recommend Me an Anime to Watch</h1>
      <button onClick={getRandomAnimeRecommendation}>Recommend</button>
      {anime && (
        <div>
          <h2>Title:{anime.title}</h2>
          <img src={anime.images.jpg.image_url} alt={anime.title} />
          <h2>Title English: {anime.title_english}</h2>
          <h2>Episodes: {anime.episodes}</h2>
          <h2>Status: {anime.status}</h2>
        </div>
      )}
      <AnimeRecommendationsCount
        AnimeRecommendationCount={AnimeRecommendationCount}
      />
    </div>
  );
}

function AnimeRecommendationsCount(props) {
  return (
    <p>
      You have been Recommended Anime{" "}
      <strong>{props.AnimeRecommendationCount}</strong> times{" "}
    </p>
  );
}


```
## Useful resources
👉  [React](https://react.dev/?ref=jonas.io) (Documentation that you should keep open at all times)

👉 Create [React App](https://create-react-app.dev/?ref=jonas.io) (This is how we'll setup our first app)

👉 [Vite: Getting Started](https://vitejs.dev/guide/?ref=jonas.io)(For real-world React apps)

👉 [Adding React URL to an HTML Document](https://gist.githubusercontent.com/gaearon/0275b1e1518599bbeafcde4722e79ed1/raw/db72dcbf3384ee1708c4a07d3be79860db04bff0/example.html)(For the "Pure React" lecture)

![daigram for JS frameworks](/ultimate-react-course-main/js_frameworks_overview.svg)