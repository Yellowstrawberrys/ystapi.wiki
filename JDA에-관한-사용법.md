# 새로운 봇 만들기

일단 봇 만드는것은 JDA 기본으로 해줍니다.
`JDABuilder builder = JDABuilder.createDefault("OTQ5NTQyNDExOTMwMDUwNTcw.YiL4SA.BJ3iUHd6849K9hAXQsuhhqeKC9E")`
`JDA jda = builder.build();`
그런다음 YSTBuilder를 jda를 넣어서 만들어 줍니다
`YSTBuilder ystbuilder = new YSTBuilder(jda);`
그런다음 addCommand(...class)를 이용하여 커맨드를 추가해줍니다
