# Setup with Split Broadcaster
1. Install OBS Studio with browser source from [Xsplit Website](https://www.xsplit.com)
2. [Create new WebPage Source](https://www.xsplit.com/broadcaster/manual/sources#webpage)
3. Get snowfall link by press `Copy` button in [Snowfall Overlay Editor](https://github.com/kerlos/snowfall-overlay)
4. fill in URL Field with your snowfall link ([example link](https://kerlos.github.io/snowfall-overlay/?view&minSize=8&maxSize=24&minSpeed=1&maxSpeed=3&amount=40&collect=1&shadow=0&image=1&width=1920&height=1080&opacity=0.3))
5. Set Resolution to match your output
6. Check `Use Custom CSS` and press `Edit CSS` button
7. Add `body { background-color: rgba(0, 0, 0, 0); margin: 0px auto; overflow: hidden; }`