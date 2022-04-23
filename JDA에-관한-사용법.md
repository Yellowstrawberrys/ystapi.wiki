# 새로운 봇 만들기

1. JDA 기본으로 봇을 생성해준다 <br/>
```
JDABuilder builder = JDABuilder.createDefault("토큰")
JDA jda = builder.build();
```
<br/>
2. YSTBuilder에 jda를 넣어, YSTBuilder를 만들어줍니다<br/>
```
YSTBuilder ystbuilder = new YSTBuilder(jda);
```
