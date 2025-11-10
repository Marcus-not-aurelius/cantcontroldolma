<script>
  import emblaCarouselSvelte from "embla-carousel-svelte";
  import { onMount, onDestroy } from "svelte";
  import blueyellow from "../lib/assets/yellowblue.mp4";
  import redgreen from "../lib/assets/redgreen.mp4";

  let emblaApi;
  let options = { loop: true };
  let previousScrollProgress = 0;
  let scrollingType = "nothing";
  let scrollTimeout;

  function onInit(event) {
    emblaApi = event.detail;

    // Add scroll event listener for direction detection
    emblaApi.on("scroll", () => {
      const currentScrollProgress = emblaApi.scrollProgress();

      // Clear any existing timeout
      if (scrollTimeout) clearTimeout(scrollTimeout);

      // Set scrolling type based on direction
      if (currentScrollProgress > previousScrollProgress) {
        scrollingType = "forward";
      } else if (currentScrollProgress < previousScrollProgress) {
        scrollingType = "backward";
      }

      previousScrollProgress = currentScrollProgress;

      // Set timeout to reset scrollingType to "nothing" after scrolling stops
      scrollTimeout = setTimeout(() => {
        scrollingType = "nothing";
      }, 150);
    });
  }

  let autoplayInterval;

  onDestroy(() => {
    clearInterval(autoplayInterval);
    if (scrollTimeout) clearTimeout(scrollTimeout);
  });
</script>

<div class="main-container">
  <div
    class="embla"
    use:emblaCarouselSvelte={{ options }}
    on:emblaInit={onInit}
  >
    <div class="embla__container">
      <div class="embla__slide {scrollingType}">
        <div class="meat">
          <div class="bg-video-wrapper">
            <video class="bg-video" autoplay muted loop playsinline>
              <source src={blueyellow} type="video/mp4" />
            </video>
            <div class="content">
              <h1>Hello</h1>
            </div>
          </div>
        </div>
      </div>
      <div class="embla__slide {scrollingType}">
        <div class="meat">
          <div class="bg-video-wrapper">
            <video class="bg-video" autoplay muted loop playsinline>
              <source src={redgreen} type="video/mp4" />
            </video>
            <div class="content">
              <h1>Hello</h1>
            </div>
          </div>
        </div>
      </div>
      <div class="embla__slide {scrollingType}">
        <div class="meat">
          <div class="bg-video-wrapper">
            <video class="bg-video" autoplay muted loop playsinline>
              <source src={redgreen} type="video/mp4" />
            </video>
            <div class="content">
              <h1>Hello</h1>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</div>

<style>
  .embla__slide {
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 2rem;
    width: 100%;
  }

  .forward {
    position: relative;
  }

  .forward::before {
    transition: 2s;
    content: "";
    position: absolute;
    left: 0;
    top: 0;
    width: 10px;
    height: 100%;
  }

  .backward {
    position: relative;
  }

  .backward::before {
    transition: 2s;
    content: "";
    position: absolute;
    left: 0;
    top: 0;
    width: 10px;
    height: 100%;
  }

  .bg-video-wrapper {
    position: relative;
    width: 100%;
    height: 100vh;
    overflow: hidden;
    border-radius: 10px;
  }
  .bg-video {
    position: absolute;
    top: 50%;
    left: 50%;
    min-width: 100%;
    min-height: 100%;
    width: auto;
    height: auto;
    transform: translate(-50%, -50%);
    object-fit: cover;
    z-index: -1;
  }
  .content {
    position: relative;
    z-index: 1;
  }
  .main-container {
  }
  .embla__container {
    width: 100vw;
    display: flex;
    padding: 10px;
    border-radius: 10px;
  }
  .embla {
    overflow-x: hidden;
  }
</style>
