# Frequently Asked Questions (F.A.Q.)

**Q**: Why would I use this engine over other Game Maker engines?

**A**: Most engines tend to try and accomplish only what is necessary for the example level(s) and do not consider flexibility and ease of use; the Mega Engine does account for all that. Plus, this engine is fully compatible with Game Maker Studio, unlike most other engines.

**Q**: What is the engine’s frame rate?

**A**: The engine runs at 60 frames per second (assuming your PC can handle it, of course)

**Q**: Where can I view the credits of the engine?

**A**: The credits can be found in the Game Information and [here](https://github.com/rafaelcp/Open-Mega-Engine/graphs/contributors).

**Q**: I ran into a bug! How do I report it?

**A**: Use the built-in GitHub [issue tracker](https://github.com/rafaelcp/Open-Mega-Engine/issues).

**Q**: I have an idea or suggestion for the engine, where do I post it?

**A**: Read the guidelines and goals. If your request is compatible, use the built-in GitHub [issue tracker](https://github.com/rafaelcp/Open-Mega-Engine/issues). Please, verify if it is not already there, though. Or better yet, implement your ideas and send a [pull request](https://github.com/rafaelcp/Open-Mega-Engine/pulls). 

**Q**: The HTML5 demo is outdated!

**A**: There is no intention to keep it updated with every code update. The demo is updated only after major code updates.

**Q**: I'm trying to make an HTML5 version of my game, but the graphics are scrambled!

**A**: This seems to be a GM bug. I use to fix this by going to **Global Game Settings**, clicking ok, and running the game again. It seems to force GM to update the HTML5 sprites texture.

**Q**: What features are planned for the 1.0 version?

**A**: You can find them [here](https://github.com/rafaelcp/Open-Mega-Engine/milestone/1).

**Q**: I want to contribute!

**A**: Read the [Guidelines for Contribution](Guidelines-for-Contribution). You may also add help sections to this wiki, teaching how to use the engine.

**Q**: What's the difference between this project and the original Mega Engine? Why should I use this one?

**A**: While the original Mega Engine provides an excellent basic structure for starting a new Mega Man game, it lacks many common functionality and its code doesn't follow good programming and software engineering practices, reducing its maintainability, readability, extendability and ease of use. This project aims to fix those problems, at least to some extent. Here is a list of additional features in relation to the original project:
- More flexibility in adding or changing content in the engine (code is more modular and less coupled; configurations are more accessible)
- More built-in enemies
- More gimmicks and effects, like wind, screen shake and flash and, optionally, allows moving platforms to persist on screen transitions (like MM5/MM9 bubbles)
- Vertical boss doors
- Automatically adds boss names to the stage select screen
- Adds W-Tanks, screws and a fully functional shop (optional) with some built-in items, like the energy balancer, shock guard and guard power up
- Fortress system
- Intro stage support
- Dialog text system
- HTML5 support (if you have the GM exporter, you can generate a browser version of your game, like the HTML5 demo available here)
- Gamepad support (desktop only)
- Friendly to multiple keyboard layouts (multiple keys assigned to shoot and jump)
- No FMOD (sound library) dependency
- More bug fixes, even in relation to the latest versions of the original project
- Maintained by the community (more updates, more people searching for bugs, etc...)
- Cons: GM Studio only.

It is still far from perfect, but we believe to be moving in the right direction. You can always check the full list of additions [here](https://github.com/rafaelcp/Open-Mega-Engine/commits/master).