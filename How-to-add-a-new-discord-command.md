# Requirements
* Follow [README](https://github.com/nephest/sc2-pulse/blob/master/README.md) instructions to set up your environment.

## How to
To create new command you need to create a class that:
* located at `src/main/java/com/nephest/battlenet/sc2/discord/event`
* implements [SlashCommand](https://github.com/nephest/sc2-pulse/blob/1.31.0/src/main/java/com/nephest/battlenet/sc2/discord/event/SlashCommand.java) interface
* is annotated with `@Component` and `@ConditionalOnProperty(prefix = "discord", name = "token")` annotations

## Example
Lets say we want to create a generic command that will print a brief profile summary. Here is a step by step guide:
* Use the API reference [https://www.nephest.com/sc2/doc/api](https://www.nephest.com/sc2/doc/api) to find the relevant endpoints
* [getCharacterSummary](https://www.nephest.com/sc2/doc/swagger-ui/index.html?configUrl=/sc2/v3/api-docs/swagger-config#/character-controller/getCharacterSummary) is the one we need for this example, it returns all the info.
* The endpoint has the following parameters: id array and depth. So we'll have to find id array next.
* A good place to find characters(and their ids) is [getCharacterTeams](https://www.nephest.com/sc2/doc/swagger-ui/index.html?configUrl=/sc2/v3/api-docs/swagger-config#/legacy-controller/getCharacterTeams) endpoint. It's basically the main search of SC2 Pulse, so you can use the same search terms.

We found what we were looking for, now it's time to create our slash command. We need to create a default constructor for it, but we must find the constructor arguments first. The easiest way to do it is to mimic API controllers. All controllers are located at `src/main/java/com/nephest/battlenet/sc2/web/controller/`. Use the API reference to find the relevant controller and method.
* for `getCharacterSummary` endpoint, the target controller is character-controller, which maps to [CharacterController](https://github.com/nephest/sc2-pulse/blob/1.31.0/src/main/java/com/nephest/battlenet/sc2/web/controller/CharacterController.java). Use `@GetMapping` annotation to find the controller's method. In our case the method we are looking for is `getCharacterSummary`