You are a contributor and you want to update the project and publish a new release?

1) Fill the tag field, incrementing the lowest number except special conditions, usually `v` + number
2) Re-write the tag as title (without `v`), plus something at will
3) Add something remarkable about this release in the description box
4) run the gradle tasks `build->build` and `shadow->shadowJar` to generate four jars under `build/lib` and drag them at the end of the page to attach them
5) click "Publish release" and take a day off to celebrate with sex, drug and rock and roll

The publishing interface looks like this:

![Imgur](https://i.imgur.com/LuxkxTN.png?1)