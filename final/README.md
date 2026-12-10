#  Project: Video Game Lore and Creative Stories Impact

**Description:** This project is how video game lore shapes its own creative story and how that influence extends beyond the game itself into community culture and other media.


**Key Facts/Inspiration:** 

1. In certain games, the lore is the story. That shape the entire game.
2. For other games, the lore and their story come from real life like in non-fiction books.
3. But, for others the lore can extend beyond the game.

## Page 1: Home
```text
Beyond the Game: The Power of Video Game Lore and Creative Stories

Video games are more than just entertainment. They are worlds filled with stories, mysteries, characters, and histories that give players a reason to explore beyond the next mission. In some games, the lore is the story, shaping the entire experience through the world's history, its characters, and the events that unfold. Every location, hidden detail, and character interaction can reveal another piece of a much larger narrative, making the game world feel alive and meaningful.

In other games, stories draw inspiration from real-life events, historical figures, cultures, and ideas found in nonfiction books. These connections can make virtual experiences feel more authentic while encouraging players to learn about the world outside the screen. Whether a story is entirely fictional or rooted in reality, video game lore has the power to inspire curiosity, spark emotions, and leave a lasting impression long after the game ends.

How Video Game Lore and Creative Stories Make an Impact

Building Immersive Worlds: Detailed histories, unique cultures, and hidden secrets make fictional worlds feel believable and encourage players to explore every corner.

Shaping the Entire Game: In lore-driven games, the history of the world and the motivations of its characters can influence the plot, gameplay, missions, and decisions players make.

Connecting Games to Real Life: Historical events, real-world cultures, biographies, and nonfiction literature can inspire game narratives, helping players discover new perspectives and ideas.

Creating Emotional Connections: Meaningful character development, personal struggles, and powerful storylines help players form lasting connections with the people and worlds they encounter.

Encouraging Curiosity and Discovery: Hidden messages, ancient records, environmental clues, and unanswered questions invite players to investigate and piece together stories for themselves.

Inspiring Creativity Beyond the Screen: Compelling lore can lead to fan theories, artwork, discussions, original fiction, and entire communities dedicated to exploring a game's universe.
```

## Page 2: About
```text
More Than a Story: Discovering the Worlds Behind Video Games

Welcome to a space dedicated to exploring the lore, creative storytelling, and real-world influences that make video games unforgettable. Every game has something to tell, whether its story unfolds through cinematic scenes, character conversations, environmental details, or pieces of history hidden throughout its world. Some games build their entire identity around an original mythology, while others draw from real events, cultural traditions, and ideas explored in books. Understanding these layers can transform the way we experience a game, turning ordinary gameplay into a deeper journey of discovery.

But for some games, the lore can extend far beyond the game itself. A fictional universe may expand through novels, comics, television series, films, companion stories, or other creative projects that reveal new perspectives and continue the narrative. Players may also keep these worlds alive through fan theories, community discussions, creative writing, and their own interpretations of unanswered mysteries. In these cases, the game's story becomes more than a feature of the experience: it becomes a shared world that continues to grow through imagination, creativity, and conversation.

How Game Lore Extends Beyond the Game

Expanding the Universe: Sequels, prequels, spin-offs, and companion stories explore characters, locations, and events that may not appear in the original game.

Bringing Stories to New Media: Novels, comics, films, and television adaptations introduce game worlds to new audiences while offering additional ways to experience familiar narratives.

Building Communities Around Lore: Fans exchange theories, analyze hidden details, debate interpretations, and work together to uncover the deeper meaning behind a game's story.

Inspiring Fan Creativity: Game lore can motivate players to create original stories, fan art, videos, music, and other works inspired by the worlds they love.

Connecting Fiction With Reality: Stories influenced by historical events, mythology, philosophy, and nonfiction literature can inspire players to explore the real-world subjects behind fictional settings.

Keeping Stories Alive: Even after the credits roll, unanswered questions, new releases, and fan interpretations allow a game's narrative to remain relevant and continue evolving in the minds of its audience.

Our Purpose

Our goal is to explore what makes video game storytelling meaningful, from the lore that shapes an entire fictional world to the creative ideas that allow its influence to spread beyond the screen. By examining original narratives, real-world inspirations, and the communities that grow around them, we celebrate the power of stories to connect people, encourage discovery, and inspire imagination.
```

## AI Session Link
https://chatgpt.com/share/6ad707ba-af5c-83e8-8a02-5ab26cdbee9f

## Week 4: Design & Layout.
- * Primary Colors: Purple/ Hex Code: #6D5DFB
- * Accent Colors: Gold/ Hex Code: #F5B942
- * Text/Background: Soft White/ Hex Code: #F9FAFB
- * Why I chose these colors is because these colors give the site a mysterious feel to it, and make it feel like your learning about these worlds and stories. While, also giving it a different feel with it's colors too.
- * Font Stack: Georgia, Times, sans serif

## Week 5: Accessibility & Layout.
- * We switched out our font sizes from pixels(px) to REMs is because of how REMS mostly adjust based on the size of our defaulted font size. As this gives the users more control over their text size, and makes the website easier to read based on what is scaled from REMs.
- * I used padding 30px to create some more space in the .cta-box, between the content and its border, making the text and button there less cramped against each other. While, I used the margin to create the space outside of the .cta-box element and centering it on the page to make it more streamlined.

## Week 7 Engineering Notes
- * Descendent selector: section.cta-box .cta-heading
- * Specificity Score: 0, 2, 1
- * The reason for this score is because it uses two class selectors and one html element selector as well. Where I used it to target the heading inside the CTA heading component specifically. So that it just focuses on that one heading element while its higher specificity allows it to override the lesser specific global style, which helps maintain the consistent purple color for the footer side of things on the bottom page.

## Week 8 Engineering Notes
- * I chose to do a 720px for my grid to split is because so that the image and text can have enough horizontal space to fit comfortably beside each other.
- * I removed the default ul margins by using margin: 0 and padding: 0. Where removing that default ul margins gave me better control of the layout. As I used flexbox align-items: center to vertically align the navigation links and logo/title as well. With that, I used a gap to create consistent spacing between the nav links instead of adding indidvidual margins and padding to each li.
- * Using a nested media query inside my feature-grid is better than putting it separately at the bottom of my css file because it keeps the responsive styling next to the grid properties it changes. Where it makes it easier to read and maintain the stylesheet too. 
- * This also includes my feature-grid, which it starts with one column on a mobile layout, while it changes to a two-column layout when its on a desktop.
## Week 9 Sub Pages
- * For my sub pages, I decided to do it within an existing page because it was easier and helped me give ideas on what my new sub pages are. 
- * Now for my first subpage called Lore and Worldbuilding is basically expanding on my Discovering Worlds page. Where it goes into a deeper look into how these developers create these worlds through history, characters, locations, and cultures. As users can access this page by going into the Discovering Worlds page and at the version bottom a link to it.
- * For my second sub-page called game, art, and sound is more focused on diving into how video game artwork, character designs, music, and sound can influence creative expression within a gaming development sphere.
- * To access the second subpage is in a link within the Creative Impact page at the bottom of the page. As it goes into even how video games can also influence artists, musicians, and other creative communites like fan games, fan-fics, or even new creations.