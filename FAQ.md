## Frequently Asked Questions

#### How can I pre-generate faster?

Chunky is designed to run as fast as possible by default. That said, your server hardware and configuration will have a huge impact on chunk generation performance. You'll want to optimize if you want to speed things up. Here are some tips:

<img align="right" width="20%" height="20%" src="https://i.postimg.cc/rFsw8P8y/waifu.png">

- Use a faster CPU. High single threaded performance is important. For example, the Intel Core i9-13900K and AMD Ryzen 9 7950X are both excellent options. Obviously, a faster CPU will generally generate chunks faster.
- In addition to having a fast CPU, make sure you have enough threads for your server. If not, you will be bottlenecked since Modern versions of Minecraft will use many threads for generation. With a host or VPS, these may be called logical cores, virtual CPUs (vCPUs), or similar in your plan.
- Run the server and world from a fast SSD. Most HDDs, especially old ones, will not be able to keep up with chunk generation and saving.