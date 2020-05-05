## Exclusive design
...

## Principles
### 1. Study Situation
* The way Larissa and Larissa alone navigates, thinks, has her own conventions, how she acces the web. What she wants to get out of the web, what her screen-reader (in this case) behaves and how she interacts with content, etc. I can't control and I shouldn't want to control the way she likes to navigate the web. That's something very specific to her and I shouldn't try to interupt that or block her in that. So I'm gonna let that flow a bit. At first I had custom events in mind with Javascript, but JAWS overwrites the context of the web and keyboard as well. So that's colliding. I'm gonna put that plan aside.

Larissa has the tendency to navigate very fast. She is used to JAWS and the way she navigates the web with a screen-reader just as I am familiar with the way I navigate the web. But when I use the JAWS screen-reader, I don't know all the short-cuts, I don't know her hacks and her short-cuts. I didn't know JAWS in the first place. And I'm not used to hear someone talking to me all the time while I also need to navigate and navigate in a different way. So I'm slow, I experience it differently. But this only occured to me, once we were testing and she just skipped through parts very fast. She interacts and receives the information in another way. Long texts are not really smart all the time. It depends on the context, but Larissa just wants to get straightforward info. 

It lies in details most of the time as well. When you start activity with "Today there is" for instance, I would've thought it's there to make as clear as possible where you are within the document. But when you test, you find Larissa already kinda knows where she is, but then you hear "Today there is" in front of every activity for instance. And at this point, I knew, skip that, we can do this smarter. Larissa would be more interessted in hearing the day number first or just a short title of the activity and will keep on listening if she really want more details.


### 2. Ignore Conventions
Put conventions aside where it's not fitting Larissa her needs. I let go of aria attributes for the biggest part, and let introduced more lists with list-items instead of tables, because Larissa personally and with her screen-reader, she is faster by checking out the list-items. Is it a convention? Or a hundred procent semantic? No, but it fits her specific needs and expectations. 

In the next paragraph there's more on this ignoring conventions, it overlaps a bit.

### 3. Prioritise identity
So, the idea is to ignore conventions, but not all of them. Okay, this might sound vague. But I think of it like this. 
What if you have to fill a bucket of water for someone else. And the convention is that you need a bucket to be able to receive that water. And or a convention is that only one size of bucket suffices. Bringing it with your hands might not be the best idea. So no, it doesn't have to be a bucket, but what if it was a pot or a bag. You can bring the water to the person in other ways. It doesn't really matter how many ways there are to bring the water to it's receiver. You should study situation and when you think a bucket is the way to go, go with a bucket. When a balloon is better, go with a balloon. It's not that you have to forcefully use your hands, just so you ignore the bucket. It's a princple that helps us as designers understand how we can get the water from A to B, that there are multiple ways, and which way best serves it's purpose for the receiving person. 


### 4. Add nonsense
Want to put Larissa in control, so no nonsense where it bothers her. But nonsense in place, and a little dynamic nonsense. Nonsense should be fun, it shouldn't be forced in. And Larissa has humor and can enjoy a joke, but her sponsors might not always be into nonsense. And she neither when she's doing something more serious in a context where she just wants to know something, but no nonsense.

I was constantly on a level of ideation where nonsense kinda should play a part within her shema. I started out with making something a little more dynamic. Like a greet which is based on time. Very simple and not really nonsense, but it's a tiny little bit better than the same old same old monotone voice of JAWS. And she can skip it by tabbing anyways.

So, what if I take a step back, and let go of the idea that nonsense can only persist within her sport schedule? What if there's a way to simply make nonsense optional. Make it an escape from her sport schedule. 

So I was thinking about a separate room. A separate page where she can go whenever she wants. And within that room is some nonsense. A place where she doesn't really need to interact to much. Just where she gets a little entertainment, a joke, some motivation. After all, her life is full of action.

So I made this room and called it the most nonsense page ever. The motivation boost machine 2000. Yes I know, it's nonsense. Yet, Larissa was amused I think during the test. And that's important. 

Now I wanted to do something with speech. Because I don't want to exhaust her. So my first approach was Aria live. Trying to update parts with Javascript for JAWS to notice it and read it.

But that didn't really turn out great. I tried it with JAWS, and there were some problems. So I tried to use it without aria live and alternative attributes. For instance, trying to put the English text of an API Joke into an HTML element and have a language attribute accordingly. People on the web were all like: with a language attribute in place, the screen-reader should detect it and change the language or try to pronounce it. 

But whatever I tried, my narrator and JAWS didn't do anything. I installed more languages, I tried a lot. But it simply didn't work. So I assumed it wouldn't work for Larissa either. Until I found out it actually could work for her, but then I already had another approach which worked better I think.

That other approach was to use the speechSynthesis Window object with JS. I was brainstorming with Ramon and he said, why not do something with more than one voice. And let them engage together.

So I started focussing on that. First I had to find out how to get different voices. You have to retrieve them and then you can put them to use. I got it up and running at some point and I thought, but Larissa will go back to this page twice and then never again because the lady says something funny, but it's all the same forever. So I thought, let's make this a little more dynamic. And I involved the quote API : https://www.freecodecamp.org/forum/t/free-api-inspirational-quotes-json-with-code-examples/311373

This way I could give Larissa some sort of motivational quote of the day. Better already. But as I said before, the idea of Ramon that some other voice engages would create even more dynamics. So I tried to get the other voice up and running. A voice that would interfere a bit with the voice that was giving Larissa her quote of the day. 

This voice would bring down the intention of the other voice by putting it away as "it's not really motivational now is it". And then the voice would do better according to himself. Which is very debatable of course.

Now I had two voices. Great, but what is the second voice gonna do, other than trying to bring the first one down a bit. I thought that the quotes were a bit serious somehow. So fun but not really fun. So for the second voice I introduced the Joke API. It holds a joke and the clue of the joke. And I let the second speaker tell Larissa that joke.

I tested it with Larissa, and no it's probably not gonna be her favorite hangout everyday. But it amused her a bit and I think that's the goal here. Get out the serious parts and relax a bit within the ongoing focus on the sport schedule. It's something that doesn't have anything to do with the sport schedule. 

For the last iteration I wanted to get more out of it. I wanted to expirement with letting the voices sing and stuff. But that was a disaster. So my finishing touch was to make the quotes and jokes random. Because they weren't at the time of testing.


