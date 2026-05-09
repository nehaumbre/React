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