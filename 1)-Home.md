# <p align="center">Rebuilding Our Own Git</p>

## :busts_in_silhouette: Our Team:
- [Arnaud Fischer - Jeck0v ](https://github.com/Jeck0v)
- [Maxime Bidan - Max ](https://github.com/Oomaxime)
- [Louis Dondey - Kae ](https://github.com/Kae134)
- [Alexis Gontier - Algont ](https://github.com/Alexis-Gontier)
<br>

> We're rebuilding Git, in Rust, **from scratch**. **From Zero to Hero**.

By reimplementing Git’s core features in Rust, we’re building **Guts**.  
This project aims to reproduce both the **plumbing** and **porcelain** commands, with a strong focus on **performance**, **modularity**, and **code clarity**.

It’s at the same time:

- a **technical challenge** (we’re learning Rust as we go),
- a **learning tool** to deeply understand how Git works,
- and an opportunity to **rethink the internal architecture** of a tool we all use daily.

---

## Documentation

Every time you finish a feature, take a few minutes to document it.  
The goal is simple: help others (and your future self) quickly understand **what your code does and why**.

- **Add a page** to the Wiki for each new feature.
- **Create subpages** if needed, to go into implementation details.

We’re not asking for a novel — just make the logic of your code **clear and accessible**.  
By breaking things down and explaining them in simple terms, you make the project easier to maintain, refactor, and extend.

> 📌 **Documentation should be a reflex.** A short explanation is better than silence.

If you do `cargo doc --open` you'll be able to display a customizable mini documentation of the code. it's therefore important to use `///` for certain parts of the code and `//` for normal comments.

---

## Tests

Don’t forget to write or update **integration tests** when you add a new feature.  
They ensure everything keeps working as expected as the project evolves.

> The further we go, the more important tests become. Treat them seriously. 💡

