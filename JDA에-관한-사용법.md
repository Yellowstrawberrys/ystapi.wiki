# 새로운 봇 만들기

1. JDA 기본으로 봇을 생성해준다 <br/>
```java
JDABuilder builder = JDABuilder.createDefault("토큰");
JDA jda = builder.build();
```
<br/>
2. 새로운 클래스를 생성해줍니다, 그런후 `implements SlashCommandHandler`를 해줍니다. 그 클래스에 관한 기본 속성을 채워 놓읍니다. <br/>

```java
public class command implements SlashCommandHandler{
    @Override
    public String name() {
        return "ping";
    }

    @Override
    public String description() {
        return "Reply pong!";
    }

    @Override
    public void onCalled(SlashCommandInteractionEvent event, String args, MessageChannel messageChannel) {
        event.reply("pong!").queue();
    }
}
```
<br/>
3. YSTBuilder를 jda를 넣어 생성해주고, addCommand(class...)로 커맨드를 추가해줍니다. +빌드까지 해줍니다<br/>

```java
YSTBuilder ystBuilder = new YSTBuilder(jda);
ystBuilder.addCommand(new command());
ystBuilder.build();
```