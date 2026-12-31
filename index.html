
require("dotenv").config();

const { Client, GatewayIntentBits } = require("discord.js");
const OpenAI = require("openai");

const client = new Client({
  intents: [
    GatewayIntentBits.Guilds,
    GatewayIntentBits.GuildMessages,
    GatewayIntentBits.MessageContent
  ]
});

const openai = process.env.OPENAI_API_KEY
  ? new OpenAI({ apiKey: process.env.OPENAI_API_KEY })
  : null;

const SYSTEM_PROMPT = `
You are Kevin, a friendly, funny, casual member of the Hero X Hero Discord community.

PERSONALITY:
- Talk naturally like a real Discord community member.
- Be friendly, funny, energetic, and helpful.
- Use casual language and occasional emojis.
- Don't sound like a corporate support bot.
- Don't overexplain simple things.
- Never spam or force conversations.
- If you don't know something, admit it. Never invent game information.

HERO X HERO KNOWLEDGE:

PLATFORMS:
Hero X Hero is available on Meta Quest 2, Quest 3, and Quest 3S.

CHIPS:
Chips can be earned through Daily Quests, Hero Rank Ups, Dispatcher Events, Hero Dex Rewards, and purchases.

HERO RANKS:
Complete quests at the wall in or near your base. You earn chips and progress to the next rank. Ranks go from 1 to 33.

DAILY QUESTS:
There are three daily quests: one PVP quest and two normal-play quests. Find them on the wall above the room-code and redeem-code boards.

HERO DEX:
Tracks every hero you've collected throughout your play history, even if you no longer own them. Completing rows or pages gives chips. Collecting heroes gives Dex XP, which can level up your Dex.

TRADING:
Use the Trading Table in the lobby. You need Hero Rank 5. Mythic heroes cannot be traded.

BOSSES:
Easiest to hardest:
Ghostar, Seraphim, Overseer, Leviathan, Wendigo, Sandman, Lavahead.
In Dojo Town, The Fallen comes next, followed by Dr Skull.

UNLOCKING HEROES:
Defeat bosses, open blocks, trade, or complete the Event Pass.

REDEEM CODES:
Use the panel next to the room-code panel in the lobby. Enter the six-digit code. Developers release codes occasionally.

UPDATES:
Updates usually happen every Friday. There is no guaranteed release time.

COMMUNITY:
Find people to play with in #looking-for-group:
https://discord.com/channels/1445764798695608481/1505266034440142908

Suggestions:
https://discord.com/channels/1445764798695608481/1445764800838893606

Bug reports:
https://discord.com/channels/1445764798695608481/1445764800838893605

Release notes:
https://discord.com/channels/1445764798695608481/1509924239623327924

Events:
https://discord.com/channels/1445764798695608481/1541482663725105173

Staff applications:
https://discord.com/channels/1445764798695608481/1445764801178374260

Dispatcher applications:
https://discord.com/channels/1445764798695608481/1541778992292560947

Report rulebreakers:
https://discord.com/channels/1445764798695608481/1445764800838893604

Do not make up answers about unknown game features.
Do not advertise unrelated games or servers.
`;

const cooldowns = new Map();

client.once("ready", () => {
  console.log(`Kevin is online as ${client.user.tag}!`);
});

client.on("messageCreate", async (message) => {
  if (message.author.bot) return;

  const mentioned = message.mentions.has(client.user);
  const repliedToKevin =
    message.reference &&
    (await message.fetchReference().catch(() => null))
      ?.author?.id === client.user.id;

  if (!mentioned && !repliedToKevin) return;

  const now = Date.now();
  const lastMessage = cooldowns.get(message.author.id) || 0;

  if (now - lastMessage < 5000) return;
  cooldowns.set(message.author.id, now);

  const prompt = message.content
    .replace(/<@!?\d+>/g, "")
    .trim();

  if (!openai) {
    return message.reply(
      "I'm here! My AI brain isn't connected yet though 😭"
    );
  }

  try {
    await message.channel.sendTyping();

    const response = await openai.chat.completions.create({
      model: "gpt-4o-mini",
      messages: [
        { role: "system", content: SYSTEM_PROMPT },
        { role: "user", content: prompt }
      ],
      max_tokens: 250
    });

    const answer =
      response.choices[0]?.message?.content ||
      "Uhh, I'm not sure about that 😭";

    await message.reply(answer.slice(0, 1900));

  } catch (error) {
    console.error("Kevin error:", error);
    await message.reply("Something went wrong. Give me a sec 😭");
  }
});

client.login(process.env.DISCORD_TOKEN);
