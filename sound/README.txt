贺卡的声音文件
==============

音效和音乐都是 Epidemic Sound 的原版：2026-12-26 用你的账号（Creator 订阅）下载，只剪掉了开头的静音、调好了音量。
例外：写字声、首页牌子的字母、喂小动物、吹蜡烛、拆礼物、动物合唱和回信的声音都是自己合成的，没有版权问题。朗读的女声是 Epidemic Sound 的 AI 配音（声音 “Erica”），也是用你的账号生成的。
请把它们只用在这张贺卡里，不要单独转发这些文件。
如果要把贺卡放到网上，请在订阅有效时发布：Epidemic Sound 规定，订阅期间发布的内容以后取消订阅也可以继续用。
AI 配音能不能用在网页贺卡里，官方说明里没有写清楚：发布之前请先问一下 Epidemic Sound 的客服。

只有首页音乐和你选的不一样：YouTube 上的《Happy Birthday (Forest Edit)》不在 Epidemic Sound 里，也不能从视频里扒
下来。现在放的是 Epidemic Sound 的《Happy Birthday (Jazz Trio Version)》，也是安静的咖啡馆风格。

换成别的声音
1. 把新的 MP3 改成表里的名字（例如 bgm.mp3），放进这个文件夹，覆盖旧文件。
2. 不用改代码。刷新页面就能听到新的声音。

小提醒
- 开头有静音的话，点击以后会觉得慢半拍：先把它剪掉。
- 两首音乐和森林声的文件本身已经调轻（iPhone 不让网页调音量）。买来的音乐一般响得多，要先调轻大约 7 分贝。
- 觉得鸟叫太响或太轻：用音频软件把 bgm-forest.mp3 调轻或调响就行，不影响音乐。
- 牌子的字母落地、小鸟把字母放回去，都是跟着 sign-letters.mp3 的时间走的：换成别的声音，动作和声音就对不上了。
- 动物合唱的嘴型和跳动的字母是跟着 choir.mp3 的节奏走的：换成别的录音，嘴型就对不上了。
- munch.mp3 要短（大约 0.3 秒），一份甜点会连着响三次；slurp.mp3 大约 1.2 秒，和喝奶昔的动画一样长。
- 音效的音量在源代码 src/lib/sound.ts 的 VOLUME 里，每个声音有一个 0 到 1 的数字（改完要重新打包）。

对照表

bgm.mp3
  用途：首页背景音乐（循环播放）
  原版：Happy Birthday (Jazz Trio Version)，Wendy Marcini
        https://www.epidemicsound.com/music/tracks/6552b240-f3ed-44a1-ac9e-e7e4bce11be3/
  你想要的：Happy Birthday (Forest Edit)，COFFEE MUSIC MODE（专辑 Winter Forest Cafe BGM，2021）
        https://www.youtube.com/watch?v=n5gAPCm49TY

bgm-forest.mp3
  用途：首页的森林声（鸟叫），和背景音乐一起循环播放，比音乐轻
  原版：Ambience, Forest, Winter Forest, Birds Singing
        https://www.epidemicsound.com/sound-effects/tracks/789fe3e7-c23b-4359-9537-b7b2f8542c30/
  改动：剪成首尾相接的循环，去掉了一声动物的低吼

sign-letters.mp3
  用途：点击首页的 “Happy Birthday” 牌子：字母掉下来，小鸟按《生日快乐歌》的前两句把它们放回去
  来源：自己合成的（不是 Epidemic Sound；这首歌的曲子早已没有版权）

bgm-memories.mp3
  用途：第二段音乐：信的最后两行字写完后开始，循环到结尾；点回首页时停止
  原版：Happy Birthday (Piano Version)，Helmut Schenker
        https://www.epidemicsound.com/music/tracks/5b1fefe1-0b4a-4aaa-8977-895663130bed/

balloon-hover.mp3 和 balloon-hover-2.mp3
  用途：鼠标移到气球上（你给的两个都用了，不同的气球轮流）；结尾的派对帽落到动物头上
  原版：Rubber, Impact, Balloon, Hit, Short, Deep
        https://www.epidemicsound.com/sound-effects/tracks/b5181a89-b87f-47d0-a67a-548416c5931e/
  第二个：Rubber, Handle, Impact, Balloon, Inflated, Catch In Hands
        https://www.epidemicsound.com/sound-effects/tracks/a7f441b9-fa6a-41a9-99eb-b5b6f05d276d/

balloon-pop.mp3 和 balloon-pop-2.mp3
  用途：点破气球（也是轮流）
  原版：Cartoon, Pop, Small Lid
        https://www.epidemicsound.com/sound-effects/tracks/5c5c3085-0e0b-4c29-bba3-c8779dc6daa9/
  第二个：Cartoon, Pop, Mouth, Finger
        https://www.epidemicsound.com/sound-effects/tracks/e46407b9-b805-4673-ae8f-f6b01c00ac04/

fireworks.mp3
  用途：点击首页中间的蛋糕，放烟花
  原版：Fireworks, Commercial, Multiple Explosions, Fizz 03
        https://www.epidemicsound.com/sound-effects/tracks/9682bfc1-feb6-448d-8691-af025e995664/

slide.mp3
  用途：横向滑动转场；兑换券放回礼物盒；回信的信纸收回信封
  原版：Swooshes, Swish, Short, Harsh, Dry 02
        https://www.epidemicsound.com/sound-effects/tracks/fc2ead45-3357-4bd3-9ed3-239aa6d94b71/

button-hover.mp3
  用途：鼠标移到按钮上
  原版：Gore, Bone, Finger, Snap
        https://www.epidemicsound.com/sound-effects/tracks/9f051406-c9b0-4b01-8b6c-e9bff603c000/

button-click.mp3
  用途：点击按钮
  原版：Objects, Writing, Pencil, Snap, Wooden
        https://www.epidemicsound.com/sound-effects/tracks/af2a32e1-903f-4e19-94ae-bbc64e59a436/

animal-1.mp3
  用途：鼠标移到首页小动物上（第一种）
  原版：Creatures, Small, Gizmo, Voice, Singing 24
        https://www.epidemicsound.com/sound-effects/tracks/e77c9b74-ae55-4c65-a92d-678462c28675/

animal-2.mp3
  用途：鼠标移到首页小动物上（第二种）
  原版：Creatures, Small, Gizmo, Voice, Singing 17
        https://www.epidemicsound.com/sound-effects/tracks/30bdb175-e591-4ce7-96ce-b17f0b27c89f/

animal-3.mp3
  用途：鼠标移到首页小动物上（第三种）
  原版：Creatures, Small, Gizmo, Voice, Singing 05
        https://www.epidemicsound.com/sound-effects/tracks/1db07a30-15e3-4c50-97f1-fe79d4f9b094/

treat-up.mp3
  用途：从首页的桌上拿起一份甜点
  来源：自己合成的（不是 Epidemic Sound）

treat-down.mp3
  用途：甜点或空杯子放回桌上
  来源：自己合成的（不是 Epidemic Sound）

munch.mp3
  用途：小动物咬一口甜点（一份甜点咬三口）
  来源：自己合成的（不是 Epidemic Sound）

slurp.mp3
  用途：小动物用吸管喝奶昔
  来源：自己合成的（不是 Epidemic Sound）

yum.mp3
  用途：吃完以后开心地“嗯嗯”，同时冒出爱心
  来源：自己合成的（不是 Epidemic Sound）

all-fed.mp3
  用途：七只动物都吃过了，一起跳起来（音乐和跳的节奏是对好的）
  来源：自己合成的（不是 Epidemic Sound）

envelope-hover.mp3
  用途：鼠标移到首页的粉色信封上；鼠标移到结尾小鸟送来的信封上
  原版：Vegetation, Tree, Twig, Snap From Branch
        https://www.epidemicsound.com/sound-effects/tracks/837d8000-1112-4c81-b551-28518525233e/

envelope-page-hover.mp3
  用途：粉色信封那一页：鼠标移到信封上；信里的礼物一个个出现；结尾的动物从纸边探出头
  原版：Cartoon, Pop, Pull Out, Release, Plop
        https://www.epidemicsound.com/sound-effects/tracks/7d87eb08-8097-4abc-ac2a-c6d6b1c1d4c6/

envelope-click-1-2.mp3
  用途：粉色信封那一页：第一次和第二次点击
  原版：Cartoon, Pop, Squeeze, Pull Body Part Out Of Hole, Pop Out
        https://www.epidemicsound.com/sound-effects/tracks/76d8d218-a236-4a81-a53c-ce42ccad3232/

envelope-click-3.mp3
  用途：粉色信封那一页：第三次点击
  原版：Paper, Handle, Paper Sheet, Thick, Hand Rub, Flatten, Slow Long Stroke, Single 02
        https://www.epidemicsound.com/sound-effects/tracks/1279343d-ad1b-4296-b38d-df6977071706/

wish-blow.mp3
  用途：按住信里的蛋糕吹气
  来源：自己合成的（不是 Epidemic Sound）

candle-out.mp3
  用途：一根蜡烛熄灭
  来源：自己合成的（不是 Epidemic Sound）

cake-wish.mp3
  用途：信里的三根蜡烛全部熄灭（许愿星飞起来，接着出现礼物）
  原版：Magic, Shimmer, Spell, Transform, Shimmer, Positive, Cure, Healing, Video Game, JRPG 05
        https://www.epidemicsound.com/sound-effects/tracks/b56a15a8-d517-4ba1-a941-3b5be120f87d/

present-open.mp3
  用途：打开一个礼物盒
  来源：自己合成的（不是 Epidemic Sound）

present-jack.mp3
  用途：黄色礼物盒里弹出小浣熊
  来源：自己合成的（不是 Epidemic Sound）

page-turn.mp3
  用途：点击信里的向下箭头，翻到下一页；从信封里拿出回信的信纸
  原版：Objects, Book, Diary, Small, Page Turn
        https://www.epidemicsound.com/sound-effects/tracks/bc53ff40-85ca-4a1e-82f1-0bca0a91e6bf/

voice-01.mp3 到 voice-11.mp3
  用途：放映胶卷时朗读标题和文字（01 是第一条胶卷，11 是最后一条）；朗读的时候音乐会自动变轻
  来源：Epidemic Sound 的 AI 配音，声音 “Erica”，没有改动音色，只剪掉了开头和结尾的静音、调好了音量
  换成自己的录音：字幕是跟着录音走的，所以换了文件还要重新对时间（在源代码里：录音放进
        art-src/epidemic/voices，MP3 文件名以 01- 到 11- 开头，运行 python3 tools/sound/voices.py，再重新打包）

writing.mp3
  用途：信里每出现一行新文字（同时有一支羽毛笔在写）；朋友写回信的时候
  来源：自己合成的写字声（不是 Epidemic Sound）

finale-cheer.mp3
  用途：结尾动画出现（欢呼）；动物合唱结束后再欢呼一次
  原版：Crowds, Children, Group, Uk, Aged 03 To 8, Shout Happy Birthday 01
        https://www.epidemicsound.com/sound-effects/tracks/d356578d-4c00-435d-8774-d449e8853440/

choir.mp3
  用途：结尾的动物合唱《Happy Birthday to You》（曲子早已没有版权，谁都可以用）
  来源：自己合成的歌声（不是 Epidemic Sound，也不是真人录音）

choir-notes.mp3
  用途：点击结尾的一只动物，它单独唱一个音（七只动物的七个音排在一个文件里）
  来源：自己合成的歌声（不是 Epidemic Sound）

chirp.mp3
  用途：结尾的小鸟送来信封，叫几声
  来源：自己合成的（不是 Epidemic Sound）

stamp.mp3
  用途：回信上换一张邮票；小鸟的信封落下
  来源：自己合成的（不是 Epidemic Sound）

postmark.mp3
  用途：回信写完，盖上邮戳
  来源：自己合成的（不是 Epidemic Sound）

letter-done.mp3
  用途：回信变成了图片，可以保存
  来源：自己合成的（不是 Epidemic Sound）

finale-orchestra.mp3
  用途：结尾动画出现（乐队）
  原版：Musical, Sample, Cartoon Orchestra, Short Reaction, Energetic, Cheerful 05
        https://www.epidemicsound.com/sound-effects/tracks/caa5b9be-cc69-4f38-8715-3f1ea89f7a8d/
