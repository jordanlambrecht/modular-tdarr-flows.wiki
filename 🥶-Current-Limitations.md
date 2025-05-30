# There are a few limitations to be aware of when using these flows

## Limitations

- **mp2 audio**: Some videos with mp2 audio may not be processed correctly. This
  is due to the way ffmpeg handles mp2 audio, which can lead to issues during
  the conversion process. I don't have a great solution for this yet and the 2ch
  AAC node will trigger review.

I highly recommend you run sample test videos through the flows before using
them on your entire library. Even then, it's recommended to go show-by-show or
movie-by-movie rather than processing thousands of videos at once. This will
help you catch any issues that may arise since all media is unique and may not
behave as expected.

Please open a pull request to this file if you find any other
limitations/issues.
