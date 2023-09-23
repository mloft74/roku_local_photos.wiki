```mermaid
flowchart TD
  startCurrTaskInit[StartCurrentImageTaskForInit]-.->listenStartCurrTaskInit[ListenForCurrentImageDoneForInit]
  listenStartCurrTaskInit-->updateCurrPosterInit([Update current poster])
  updateCurrPosterInit-.->|Image loads|fadeInit[FadeInForInit]
  fadeInit-->startSwap[StartSwapAnimation]
  startSwap-->|Start swapping animation|animation[m.animation]
  animation-.->listenAnimation[ListenForSwapAnimationDone]
  listenAnimation-->startCurrTask[StartCurrentImageTask]
  listenAnimation-->|Start timer|timer[m.timer]
  timer-.->swap[SwapPosters]
  swap-->startSwap
  startCurrTask-.->listenStartCurrTask[ListenForCurrentImageDone]
  listenStartCurrTask-->updateNextPoster([Update next poster])
```