## Requirements
* Follow [README](https://github.com/nephest/sc2-pulse/blob/master/README.md) instructions to set up your environment.
* SC2 Pulse uses [Discord4J](https://discord4j.com/), you might want to read the docs.
* Create a test discord server, set the `discord.token` and `discord.guild`(test server id) application properties, and invite your bot to the test channel. This will allow you to instantly update the slash command definitions, which is great for tests.

## How to
To create a new command you need to create a class that:
* located at `src/main/java/com/nephest/battlenet/sc2/discord/event`
* implements [SlashCommand](https://github.com/nephest/sc2-pulse/blob/1.31.0/src/main/java/com/nephest/battlenet/sc2/discord/event/SlashCommand.java) interface
* is annotated with `@Component` and `@ConditionalOnProperty(prefix = "discord", name = "token")` annotations

## Example
Lets say we want to create a generic command that will print a brief profile summary. Here is a step by step guide:
* Use the API reference [https://www.nephest.com/sc2/doc/api](https://www.nephest.com/sc2/doc/api) to find the relevant endpoints
* [getCharacterSummary](https://www.nephest.com/sc2/doc/swagger-ui/index.html?configUrl=/sc2/v3/api-docs/swagger-config#/character-controller/getCharacterSummary) is the one we need for this example, it returns all the info.
* The endpoint has the following parameters: id array and depth. So we'll have to find id array next.
* A good place to find characters(and their ids) is [getCharacterTeams](https://www.nephest.com/sc2/doc/swagger-ui/index.html?configUrl=/sc2/v3/api-docs/swagger-config#/legacy-controller/getCharacterTeams) endpoint. It's basically the main search of the SC2 Pulse, so you can use the same search terms.

We found what we were looking for, now it's time to create our slash command. We need to create a default constructor for it, but we must find the constructor arguments first. The easiest way to do it is to mimic API controllers. All controllers are located at `src/main/java/com/nephest/battlenet/sc2/web/controller/`. Use the API reference to find the relevant controller and method.
* For `getCharacterSummary` endpoint, the target controller is character-controller, which maps to [CharacterController](https://github.com/nephest/sc2-pulse/blob/1.31.0/src/main/java/com/nephest/battlenet/sc2/web/controller/CharacterController.java). 
    * Use `@GetMapping` annotation to find the controller's method. In our case the method we are looking for is `getCharacterSummary` because its annotation `@GetMapping("/{ids}/summary/1v1/{depthDays}")` matches the path in the API reference.
    * You can also use the browser's address bar to find the method, select the endpoint and it will show you the method name.
    * As you can see, the method uses `playerCharacterSummaryDAO.find(ids, OffsetDateTime.now().minusDays(depth))` call to return the results, which maps to `PlayerCharacterSummaryDAO playerCharacterSummaryDAO` property, so the target class is PlayerCharacterSummaryDAO. We found one of the constructor arguments.
* Repeat the same steps for `getCharacterTeams` endpoint. It will lead you to the `LadderCharacterDAO` class.
Here is how our class will look like:
```java
@Component
@ConditionalOnProperty(prefix = "discord", name = "token")
public class Summary1v1SlashCommand
implements SlashCommand
{

    private final LadderCharacterDAO ladderCharacterDAO;
    private final PlayerCharacterSummaryDAO summaryDAO;
    private final DiscordBootstrap discordBootstrap;

    @Autowired
    public Summary1v1SlashCommand
    (
        LadderCharacterDAO ladderCharacterDAO,
        PlayerCharacterSummaryDAO summaryDAO,
        DiscordBootstrap discordBootstrap
    )
    {
        this.ladderCharacterDAO = ladderCharacterDAO;
        this.summaryDAO = summaryDAO;
        this.discordBootstrap = discordBootstrap;
    }
}
```
So here are the LadderCharacterDAO and PlayerCharacterSummaryDAO objects. DiscordBootstrap is just a utility class that we will use later. Let's implement the SlashCommand interface now.

### generateCommandRequest()
This is where you can define all variables, description, and name for your command. 
```java
@Override
public ImmutableApplicationCommandRequest.Builder generateCommandRequest()
{
    return ImmutableApplicationCommandRequest.builder()
        .name("1v1-summary")
        .description("League, games played; Last, avg, and max MMR; 1v1 only")
        .addOption(ApplicationCommandOptionData.builder()
            .name("name")
            .description("name, btag#123, [cLaNtAg]. Clan tag is case sensitive.")
            .type(ApplicationCommandOption.Type.STRING.getValue())
            .required(true)
            .build())
        .addOption(ApplicationCommandOptionData.builder()
            .name("depth")
            .description("Depth in days. Default and max is 120 days. Unlimited for BattleTags.")
            .type(ApplicationCommandOption.Type.INTEGER.getValue())
            .minValue(1.0)
            .required(false)
            .build());
}
```
The builder is pretty self-explanatory.

### getCommandName()
```java
@Override
public String getCommandName()
{
    return "1v1-summary";
}
```
Just return the name from the generateCommandRequest method.

### handle()
This is where our business logic goes.
```java
@Override
public Mono<Message> handle(ChatInputInteractionEvent evt)
{
}
```
Get the arguments like this
``` java
String name = DiscordBootstrap
    .getArgument(evt, "name", ApplicationCommandInteractionOptionValue::asString, "defaultName");
long depth = DiscordBootstrap
    .getArgument(evt, "depth", ApplicationCommandInteractionOptionValue::asLong, 120); //120 is default value here
```
And then repeat the controller's logic

Find the characters
```java
Map<Long, LadderTeamMember> characters = ladderCharacterDAO.findDistinctCharacters(name).stream()
    .collect(Collectors.toMap(c->c.getMembers().getCharacter().getId(), LadderDistinctCharacter::getMembers));
```
Use this data to find the summary
```java
List<PlayerCharacterSummary> summaries = summaryDAO
    .find(characters.keySet().toArray(Long[]::new), OffsetDateTime.now().minusDays(depth));
```
Generate the response
```java
//use StringBuilder when you concat the Strings in a loop
StringBuilder description = new StringBuilder();
for(PlayerCharacterSummary summary : summaries)
{
    LadderTeamMember member = characters.get(summary.getPlayerCharacterId());
    description.append(DiscordBootstrap.generateCharacterURL(member))
        .append("\n")
        .append("**").append(summary.getGames()).append("** | **")
        .append(summary.getRatingLast()).append("**")
        .append("/").append(summary.getRatingAvg())
        .append("/").append(summary.getRatingMax())
        .append("\n\n");
}
```
Send the response
```java
EmbedCreateSpec.Builder embed = discordBootstrap.embedBuilder()
    .title("1v1 Summary")
    .description(description.toString());
return evt.createFollowup()
    .withEmbeds(embed.build());
```
We use discord embed here, but you can use plain text if you want, just use the `.withContent` method instead of `withEmbeds`. You **must** use evt.createFollowup() to begin your response.

### Reference implementation
* [Summary1v1SlashCommand](https://github.com/nephest/sc2-pulse/blob/master/src/main/java/com/nephest/battlenet/sc2/discord/event/Summary1v1SlashCommand.java)
* [Summary1v1SlashCommandTest](https://github.com/nephest/sc2-pulse/blob/master/src/test/java/com/nephest/battlenet/sc2/discord/event/Summary1v1SlashCommandTest.java)

## Tips
### Enum arguments
Most likely you will stumble upon some enums along the way. Here is an example for Region enum arguments.

Defining the arguments
```java
.addOption(ApplicationCommandOptionData.builder()
    .name("region")
    .description("Region filter")
    .type(ApplicationCommandOption.Type.STRING.getValue())
    .addAllChoices(DiscordBootstrap.generateChoices(conversionService, Region::getName, Region.values()))
    .build())
```
Here we generate a predefined list of choices out of the Region enum, and we use the `getName` method to label the values. You should always convert enums to Strings because it's much more user-friendly than plain integers.

Reading the arguments 
```java
Region region = DiscordBootstrap
    .getArgument(evt, "region", v->conversionService.convert(v.asString(), Region.class), Region.EU);
```
Here we use the ConversionService to convert raw strings to enum objects, with EU region being the default value. You can add a conversion service to your command handler by using the qualifier `@Qualifier("mvcConversionService") ConversionService conversionService`(see reference implementation)

### Streams
Use [Streams](https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/util/stream/Stream.html) to manipulate the collections of data in a declarative way
```java
List<PlayerCharacterSummary> summaries = summaryDAO
    .find(characters.keySet().toArray(Long[]::new), OffsetDateTime.now().minusDays(depth)).stream()
    .filter(s->race == null || s.getRace() == targetRace)
    .sorted(Comparator.comparing(PlayerCharacterSummary::getRatingLast).reversed())
    .limit(maxLines)
    .collect(Collectors.toList());
``` 