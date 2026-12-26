
---

## 1-Recap

![[Pasted image 20261224203430.png]]

![[Pasted image 20261224203532.png]]

لو انا في ال bash وعايز اعمل global variable بستخدم ال export جوه ال  bash فقط

![[Pasted image 20261224203735.png]]

لو انا جوه c file وعايز اعمل global variable 

![[Pasted image 20261224204015.png]]

المفروض كل واحد بيكون ليه copy او نسخة خاصه بيه 

![[Pasted image 20261224204056.png]]

هنخلي الاتنين يبصوا على نفس المكان في ال  memory بس كده انا بعمل shallow copy  

![[Pasted image 20261224204207.png]]

لو p2 قررت تكتب هيتعملها copy  خاصه بيها هيا بس  بس في ال  interview قول deep copy عادي 

## 2- How to add environment variables


![[Pasted image 20261224204619.png]]

كده بتعرف ال process  ID بتاع ال shell دي ال  PID
![[Pasted image 20261224204715.png]]

كده بيوضح ال Environment variables  اللي بيشوفها 

![[Pasted image 20261224205013.png]]


![[Pasted image 20261224205039.png]]

ال environment ده بيحصله read في ال  process الاولى اسمها init process 

![[Pasted image 20261224205339.png]]

مشكلة **Command Conflict** بتحصل لما يكون عندك أكتر من برنامج تنفيذي (Executable) بنفس الاسم، لكن موجودين في Directories مختلفة داخل الـ `PATH`.

![[Pasted image 20261224205508.png]]

![[Pasted image 20261224205520.png]]

![[Pasted image 20261224205604.png]]

![[Pasted image 20261224205627.png]]

![[Pasted image 20261224205739.png]]

new custom env variable 

![[Pasted image 20261224210425.png]]

ال  env variable هيا global var بس بيتعمل في اول process 

## 3-Shell Env Variable Update

![[Pasted image 20261224210712.png]]

Package with each other 


![[Pasted image 20261224210814.png]]

عايز كل مره ال shell دي بتقوم احط فيها ال  env var ال costume بتاعي 

![[Pasted image 20261224210915.png]]

لازم افهم نوع ال shell  الاول 

عايز اعمله بطريقه من غير ما اعمل restart لل  machine بتاعتي 

![[Pasted image 20261224211055.png]]

عايز اخلي ال  a.out متشاف معايا على طول 

![[Pasted image 20261224211147.png]]

![[Pasted image 20261224211156.png]]

لو قفلت ورحت فتحت terminal تانيه هتلاقي كل حاجة رجعت ي ما هيا 

عايز افضل محافظ على التغيير ده على طول 

![[Pasted image 20261224211315.png]]

ال  bash هنا لما يقوم بيروح يبص على file معين بيروح عنده ويعمله execute 

![[Pasted image 20261224211429.png]]

ال  bash بتروح تعمل run لحاجة اسمها bashrc

![[Pasted image 20261224211510.png]]

ده script بعمل run لوحده اول ما تفتح ال shell دي 

في linux لو عايز اخلي file يكون hidden بخلي الاسم يبدأ ب dot 

![[Pasted image 20261224211634.png]]

![[Pasted image 20261224211657.png]]

مسحه هنا لما اقفل وافتح ال terminal ايه اللي هيحصل ؟

![[Pasted image 20261224211726.png]]

اختفت الالوان 


![[Pasted image 20261224211741.png]]

![[Pasted image 20261224211807.png]]

كده رجعناه عندنا 

![[Pasted image 20261224211821.png]]

![[Pasted image 20261224211922.png]]

هو غير دي في ال bashrc 

![[Pasted image 20261224211939.png]]

هتلاقي الالوان اختفت 

![[Pasted image 20261224212003.png]]



![[Pasted image 20261224212026.png]]
![[Pasted image 20261224214705.png]]

الحاجات دي ظهرت منين ؟؟ انا ماسح ال  bashrc كله 

![[Pasted image 20261224214851.png]]


![[Pasted image 20261224214904.png]]

هنا بيقلك ده system wide يعني متشاف على ال system كله 

![[Pasted image 20261224214955.png]]

ده بيحصله run الاول لما يخلص بيروح يشوف هل انت عندك bashrc تاني لو عندك هيروح يعمله run ويعمل overwrite على ال  bashrc ده 

مش كل ال shell بتعمل نفس الكلام ده علشان احنا  bash بنعمل كده 

![[Pasted image 20261224215215.png]]

![[Pasted image 20261224215302.png]]


![[Pasted image 20261224215310.png]]


ده ال default بتاعها 

اللي بيعمل كده هو ال bash script نفسه اللي جوه ال bash نفسها 

![[Pasted image 20261224215440.png]]


اللي بيعمل run لل bash هيا ال terminal وبعدين ال bash يعمل run لل bashrc 

ال bash بتكون شغاله عادي بس مش هتاخد منك حاجة غير بعد ال  enter 

![[Pasted image 20261224215903.png]]

كده هو بيرجع كل حاجة زي ما كانت 

![[Pasted image 20261224215947.png]]

![[Pasted image 20261224215955.png]]

![[Pasted image 20261224220008.png]]

كده بطبع التاريخ اول ما افتح ال terminal خد بالك هيا بتعمل run مره وحده بس 

![[Pasted image 20261224220042.png]]

![[Pasted image 20261224220125.png]]

هترجع الدنيا كلها زي ما كانت 

ال `PS1` اختصار لـ **Primary Prompt String**، وهو متغير خاص بالـ Bash مسؤول عن شكل السطر اللي بيظهر قبل ما تكتب أي أمر في الـ Terminal.

![[Pasted image 20261224220418.png]]

![[Pasted image 20261224220502.png]]

ال source هنا بقله ده source وعايزك تعمله execute 

bashrc= bash run command 


![[Pasted image 20261224220912.png]]

ال .profile ده file برضوا بيحصله run مره وحده لما بعمل login 

اول مره وانا بعمل login على ال  user بتاعي ال  .profile ده بيحصله rum 

![[Pasted image 20261224221045.png]]

بحصله run لما بعمل login من ال SHELL انا هنا بستخدم ال GUI  

![[Pasted image 20261224221248.png]]

![[Pasted image 20261224221340.png]]

ال service ده بديل ال profile 

ال profile ده للحاجات ال basic اوي 

![[Pasted image 20261224221628.png]]

لو عملت login من هنا هلاقي اللي انا كاتبه في ال profile ظهرلي 

![[Pasted image 20261224221739.png]]

![[Pasted image 20261224221753.png]]

![[Pasted image 20261224221809.png]]

لو رحت لل root هل profile دي هتظهر معايا ؟ 

لانه ال .profile دي بتاعت ال user 

![[Pasted image 20261224221906.png]]

ال root ليه ال  .profile الخاصه بيه 

![[Pasted image 20261224221933.png]]

كل user ليه ال profile بتاعته 

لو ال  user ملوش profile بروح اعمل run لل basic profile ![[Pasted image 20261224222102.png]]

ده اسمه global profile 

![[Pasted image 20261224222156.png]]

login from the terminal 

![[Pasted image 20261224222217.png]]

اللي بيعمل run  لل .profile هو ال bash برضوا 

علشان كده مش هينفع GUI لانه ال GUI لما بتقوم مش بتعمل run ل bash 

![[Pasted image 20261224222410.png]]

![[Pasted image 20261224222434.png]]

 ال  .profile ده كده generic كل الناس هتعمله run 
## 4-Type of Commands

![[Pasted image 20261224222608.png]]

اي حاجة تحت path تعتبر external command 

![[Pasted image 20261224222740.png]]

ممكن ازود عليهم عادي فيه منهم linux command وفيه منهم  مش linux command 

الـ **External Command** ممكن يكون أمرًا معروفًا في Linux، وممكن يكون برنامج أنت اللي كتبته بنفسك.

المهم إنه يكون برنامجًا تنفيذيًا مستقلًا عن الـ Shell، وليس جزءًا من الكود الداخلي للـ Shell.

![[Pasted image 20261224222841.png]]

![[Pasted image 20261224222915.png]]

طيب ليه مش بنحط كل اللي محتاج privilege في ال sbin واللي مش محتاج bin  وخلاص ؟  

![[Pasted image 20261224223034.png]]

انا هنا بعدل حاجة في ال system  نفسه 

![[Pasted image 20261224223121.png]]


![[Pasted image 20261224223429.png]]

هيا جوه ال shell نفسه 

![[Pasted image 20261224223503.png]]

ال  cp external

تختلف من shell ل  shell 

![[Pasted image 20261224223635.png]]


![[Pasted image 20261224223659.png]]

![[Pasted image 20261224223805.png]]

![[Pasted image 20261224223846.png]]

![[Pasted image 20261224223858.png]]

![[Pasted image 20261224223915.png]]

![[Pasted image 20261224223922.png]]

ال  alias هيا حرفيا  reference 

![[Pasted image 20261224224013.png]]

ده كده ملوش معنى 

![[Pasted image 20261224224037.png]]

اللي بيعمل run لل alias هو ال  bashrc 

![[Pasted image 20261224224105.png]]

![[Pasted image 20261225001518.png]]

![[Pasted image 20261225001534.png]]

![[Pasted image 20261225001552.png]]

ال fady هنا معتمدة على ال user علشان ~ لو عملت login ب user تاني مش هتشتغل 

![[Pasted image 20261225001734.png]]

![[Pasted image 20261225002035.png]]

لو عايز تعرف المكان بتاعها 

![[Pasted image 20261225002053.png]]

لازم يكون external command 

![[Pasted image 20261225002123.png]]

بيدور على الحاجات اللي تحت ال path بس 

![[Pasted image 20261225002226.png]]

## 5-Some Linux Command

![[Pasted image 20261226011439.png]]

لو ال file كبير اكبر من ال tty هتكون مشكلة بالنسبة ليا علشان كده يفضل تستخدم ال  cat مع الfiles الصغيرة 

![[Pasted image 20261226011609.png]]

![[Pasted image 20261226011657.png]]

ال less بتديك الاتاحية انك تدور على pattern 

![[Pasted image 20261226011908.png]]

![[Pasted image 20261226012109.png]]

كده هيقلك 10 سطور اطبعت 

![[Pasted image 20261226012155.png]]


![[Pasted image 20261226012352.png]]

![[Pasted image 20261226012454.png]]

بلاش تستخدم ال  more النظام بتاعها وحش 

ال cat و ال head  وال tail مش بيسخدم مع folders طبعا وبيكونوا طباعة بس 

![[Pasted image 20261226012839.png]]


![[Pasted image 20261226013110.png]]


![[Pasted image 20261226013056.png]]

![[Pasted image 20261226013159.png]]

العلاقة اللي تحت اللي هيا ال ^  دي يعني ctrl 

![[Pasted image 20261226013320.png]]

ال VIM ده اقوى من VS Code

![[Pasted image 20261226013406.png]]

فيها search زي ال  less 

## 6-Vim

![[Pasted image 20261226013805.png]]

ال  navigation بقعد ادور بالاسهم وكده مش بعرف اعدل او اضيف 

![[Pasted image 20261226013847.png]]

![[Pasted image 20261226014010.png]]

علشان اعمل save لل  file بخش command mode 

![[Pasted image 20261226014124.png]]

w --> save (write)

q--> quit

wq --> save and quit

q!--> quit without save force quit

لانك لو عدلت وعايز تعمل quite مش هيرضى لازم يا تعمل wq يا تعمل q! من غير ما تحفظ 

dd --> delete line 

u--> undo 

yy--> copy 

p--> paste 


![[Pasted image 20261226014658.png]]


لو عايز اعمل copy لحاجة معينة من السطر بدوس v وبختار وبعدها y  وبعدها p هيطبعه 

لو عايز امسح وانا في ال  navigation بدوس x

هتستخدم vim لو مفيش عندي GUI 

![[Pasted image 20261226015151.png]]


## 7-Wildcard search

![[Pasted image 20261226015257.png]]

كده هو هيعمل LIST لكل حاجة اخرها PDF 

![[Pasted image 20261226015447.png]]

انت فاكر اول 3 حروف لكن مش فاكر اخر حرف 

![[Pasted image 20261226015518.png]]

اول حرف من a لحد c 

![[Pasted image 20261226015625.png]]

![[Pasted image 20261226015658.png]]

![[Pasted image 20261226015713.png]]

![[Pasted image 20261226015808.png]]

![[Pasted image 20261226015854.png]]

## 8-File Descriptors

![[Pasted image 20261226020258.png]]

ال 3  دول اللي في المربع الازرق بيكلموا ال file descriptors 

![[Pasted image 20261226020402.png]]

لما عمل vim هو راح كتب 

![[Pasted image 20261226020433.png]]

هل فيه طريقة اسهل للموضوع ده ؟

![[Pasted image 20261226032124.png]]

![[Pasted image 20261226032141.png]]

اخدت الحاجات دي ورحت دخلتها جوه file 

كانك عملت هنا حاجة اسمها redirection 

بدل ما كنت هتطبع على ال terminal رحت طبعت جوه file 

![[Pasted image 20261226032320.png]]

ال <<  دي كده بعمل append 

بيحط سطر جديد لوحده 

![[Pasted image 20261226032459.png]]

اي process بتتعمل في linux بيتعمل معاها file descriptor 

![[Pasted image 20261226032559.png]]

ال  0 و 1 و 2 كلهم بيشاروا على ال terminal بتاعتي 

![[Pasted image 20261226032635.png]]

بالاصح ال buffer 

![[Pasted image 20261226032723.png]]

ال 0و1و2 اتعملوا by default اول ما اتعمل cat 

![[Pasted image 20261226032801.png]]

ال 3 ارقام دي طلعوا short cut لل 3 حاجات اللي لونهم اصفر دول 

هما نفس الحاجة لو ملاحظ

![[Pasted image 20261226032920.png]]

لو عايز اعمل print لحاجة هستخدم 1 لو عايز اعمل scan هستخدم 0  لو عايز اطلع error هستخدم 2

![[Pasted image 20261226033135.png]]

ال \n عملت flush لل buffer 

![[Pasted image 20261226033215.png]]

![[Pasted image 20261226033318.png]]

ال 1 هنا بقى بيشاور على ال file 

بدل ما كنت هطبع على ال terminal رحت اخدت ال output بتاعي وهطبعه على ال file 

![[Pasted image 20261226033601.png]]

![[Pasted image 20261226033921.png]]


الـ `/dev/pts/0` هو ملف الجهاز الخاص بالـ Pseudo Terminal.

يعني الـ Input والـ Output والـ Error كلهم مرتبطين بنفس الـ Terminal.

![[Pasted image 20261226034152.png]]


![[Pasted image 20261226034044.png]]

![[Pasted image 20261226034119.png]]


![[Pasted image 20261226034444.png]]

كده عايز اوصل لل printf ال library 

ال man man بتخليك لتوصل للارقام علشان تعرفك 

![[Pasted image 20261226034554.png]]

![[Pasted image 20261226034637.png]]

طالب منك هنا fd

![[Pasted image 20261226034657.png]]

![[Pasted image 20261226034738.png]]

في الحالات ال3 دي حط 1 و 2 و 3 في ال fd وطبع كده 

![[Pasted image 20261226034834.png]]

![[Pasted image 20261226034842.png]]

![[Pasted image 20261226034908.png]]

ال 3 دي مش موجودة اصلا علشان كده مش هتشتغل 

ال 0 و 1و 2 طبعوا لانه زي ما انت شايف كده كلهم بيشاروا على ال terminal دلوقت 

![[Pasted image 20261226035052.png]]

مش صح تحط 0 هنا لانه standard هتاخد input المفروض 

![[Pasted image 20261226035206.png]]

![[Pasted image 20261226035227.png]]

ايه اللي حصل هنا ؟؟

![[Pasted image 20261226035255.png]]

ال redirection تم فعلا لكن هو تم على رقم 1 


![[Pasted image 20261226035431.png]]

ده كده باثر على fd 2 

![[Pasted image 20261226035504.png]]

في تاني طباعه طبع لانه 2 لسه بيشاور على ال terminal 

![[Pasted image 20261226035528.png]]

![[Pasted image 20261226035708.png]]

لما اعملها مرتين كده باثر على رقم 2

هو طبع hello جوه ال file لانه رقم 1 بتشاور على ال file 

![[Pasted image 20261226035808.png]]

![[Pasted image 20261226035900.png]]

ال 2 طبع في ال file برضوا 

![[Pasted image 20261226040008.png]]

![[Pasted image 20261226040049.png]]

![[Pasted image 20261226040118.png]]

ال file خد رقم 1

![[Pasted image 20261226040140.png]]

هنا العكس 

![[Pasted image 20261226040156.png]]

![[Pasted image 20261226040250.png]]

![[Pasted image 20261226040321.png]]

![[Pasted image 20261226040336.png]]

هنا بياخد ال input من ال file 

![[Pasted image 20261226102445.png]]

![[Pasted image 20261226102502.png]]

![[Pasted image 20261226102542.png]]

في الحالة دي cout عملت overwrite على cerr 

وبعدين عملت append بال  cout التانية 

![[Pasted image 20261226102842.png]]

![[Pasted image 20261226102857.png]]

![[Pasted image 20261226103035.png]]

![[Pasted image 20261226103236.png]]

**1.** الـ Shell فتح الملف ومسح المحتوى القديم بسبب `>`.

![[Pasted image 20261226103646.png]]


![[Pasted image 20261226103403.png]]

![[Pasted image 20261226103426.png]]

![[Pasted image 20261226103456.png]]

![[Pasted image 20261226103526.png]]

**الخلاصة:** البرنامج قرأ الـ Output بتاع نفسه على إنه Input، لأنك رابط الـ `stdin` والـ `stdout` بنفس الملف. وكمان `cin >> x` بتقرأ لحد أول white-space، عشان كده جاب `hello` بس مش السطر كله.

![[Pasted image 20261226104015.png]]


![[Pasted image 20261226105309.png]]

ال  g++ هيطبع ال error على 2 

متكتبش error message  جوه cout 

![[Pasted image 20261226111226.png]]

ال  return 0 بتظهر في ال shell لانها parent لل  a.out 

![[Pasted image 20261226111333.png]]

ده لو خليتها return 2 بدل 0

![[Pasted image 20261226111447.png]]

اللي ls هو اللي رجع ال 2 و 0 في الاخر 

![[Pasted image 20261226111710.png]]

![[Pasted image 20261226111740.png]]

![[Pasted image 20261226111755.png]]

انا دلوقت عايز اعمل read لل  file ده جوه ال  main.cpp

![[Pasted image 20261226111940.png]]


عايز افتح الfile ده هستخدم open دي عبارة عن system call مش c standard

![[Pasted image 20261226112307.png]]

دي ال flags 

![[Pasted image 20261226112336.png]]

![[Pasted image 20261226112351.png]]

![[Pasted image 20261226112407.png]]

![[Pasted image 20261226112418.png]]

![[Pasted image 20261226112436.png]]

![[Pasted image 20261226115758.png]]

خد بالك هنا مش بيعمل create لل file 

![[Pasted image 20261226115833.png]]

![[Pasted image 20261226115856.png]]

مينفعش ال x تكون unsigned 

عايز اعمل write 

![[Pasted image 20261226115933.png]]

![[Pasted image 20261226120049.png]]

![[Pasted image 20261226120114.png]]

![[Pasted image 20261226120129.png]]

ال open عملت fd جديد 

![[Pasted image 20261226120253.png]]

قصدة ب incremental يعني هيزود عن اخر fd بواحد 

![[Pasted image 20261226120330.png]]

![[Pasted image 20261226120350.png]]

![[Pasted image 20261226120400.png]]

![[Pasted image 20261226120442.png]]

فيه file معمله open من ال current process 

![[Pasted image 20261226120515.png]]

لو عايز اكتب في اي file لازم اطلع ال fd بتاعه بال open الاول 

![[Pasted image 20261226120617.png]]

![[Pasted image 20261226120645.png]]

![[Pasted image 20261226120718.png]]


![[Pasted image 20261226121209.png]]

السطر رقم 29 برجع الoffset في ال  file لصفر تاني 

![[Pasted image 20261226121219.png]]

![[Pasted image 20261226121757.png]]

![[Pasted image 20261226132044.png]]

## 9-links

![[Pasted image 20261226132130.png]]

![[Pasted image 20261226132241.png]]

ايه الفرق ؟

![[Pasted image 20261226132312.png]]

![[Pasted image 20261226132354.png]]

![[Pasted image 20261226132420.png]]

![[Pasted image 20261226132436.png]]

ال file2 مش هعرف اشوف الحاجات اللي جواه اعتبره كانه reference 

![[Pasted image 20261226132604.png]]

![[Pasted image 20261226132623.png]]

ال soft-link جواه ال  path بتاع اللي بيشاور عليه 

![[Pasted image 20261226132713.png]]

دي حاجة اسمها bad link 

![[Pasted image 20261226132759.png]]

![[Pasted image 20261226132820.png]]

![[Pasted image 20261226132835.png]]

ممكن اعمله run عادي 

![[Pasted image 20261226132912.png]]

ال addresses مختلفه 

![[Pasted image 20261226132927.png]]

![[Pasted image 20261226133007.png]]

![[Pasted image 20261226133059.png]]

ال size هنا 5 byte 

![[Pasted image 20261226133222.png]]

نفس الحاجة بالظبط 

![[Pasted image 20261226133249.png]]

![[Pasted image 20261226133302.png]]

![[Pasted image 20261226133420.png]]

![[Pasted image 20261226133454.png]]

نفس الحاجة بالظبط ايه اللي حصل ؟

الحقيقة انه ال  hard link مش بياخد size في ال HDD اصلا 

![[Pasted image 20261226133611.png]]

نفس المكان في ال MEMORY لكن الاسم مختلف 

![[Pasted image 20261226133644.png]]

انت لو حذفت المكان بالغلط متقلقش فيه حد تاني بيشاور على نفس المكان ده 
نفس فكرة ال shared pointer علشان كده بيستخدم في ال backup 

دي مشكلة لو عايز احذف مكان معين هضطر ادور على كل اللي بيشاروا واروح احذفهم ودي مشكلة 

علشان كده ال hard link مش موجود في ال windows 

![[Pasted image 20261226134123.png]]

HL stand for Hard link 

![[Pasted image 20261226134152.png]]

مش نفس المكان اللي فوق اصلا 

![[Pasted image 20261226134250.png]]

![[Pasted image 20261226134256.png]]

ال soft link عادي علشان هو شال ال absolute path 

ال soft link مش بتشيل الaddress بتشيل المكان اللي هو ال  path 

ال HL العكس بقى بتشيل ال Address 

![[Pasted image 20261226134650.png]]

بص على الرقم عندي كام واحد بيشاور على ال memory  دي 

![[Pasted image 20261226134803.png]]

فيه 3 بيشاوروا على الحته اللي انا فيها 

ازاي ؟

![[Pasted image 20261226135015.png]]


![[Pasted image 20261226134938.png]]


كده بزود عدد الطرق اللي هتخليني اوصل لل folder ده 

![[Pasted image 20261226135113.png]]

هو علشان اسمح ال folder ده لازم امسح كل حاجة جواه علشان معرفش اوصله تاني 

