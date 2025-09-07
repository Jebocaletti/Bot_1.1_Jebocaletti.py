import discord
from discord.ext import commands
from collections import Counter
import random

intents = discord.Intents.default()
intents.message_content = True

bot = commands.Bot(command_prefix="!", intents=intents)

@bot.event
async def on_ready():
    print(f"Hemos iniciado sesión como {bot.user}")

@bot.command()
async def hello(ctx):
    await ctx.send(f"Hola, soy un bot {bot.user}!")

@bot.command()
async def heh(ctx, cantidad: int = 5):
    await ctx.send("he" * cantidad)

@bot.command()
async def saludo(ctx):
    await ctx.send("Soy un bottt")

@bot.command()
async def saludo_nombre(ctx, nombre: str):
    await ctx.send(f"Hola, {nombre}")

@bot.command()
async def suma(ctx, numero1: int, numero2: int):
    await ctx.send(f"La suma de {numero1} + {numero2} es {numero1 + numero2}")

@bot.command()
async def roll(ctx, dados: str):
    try:
        cantidad, caras = map(int, dados.lower().split('d'))
    except:
        return  # Silencio si hay error de formato

    resultados = [random.randint(1, caras) for _ in range(cantidad)]
    conteo = Counter(resultados)
    mas_comun = conteo.most_common(1)[0]

    resultado_texto = '; '.join(str(r) for r in resultados)
    await ctx.send(
        f"🎲 Resultados: {resultado_texto}\n"
        f"🔁 Número más común: {mas_comun[0]} (apareció {mas_comun[1]} veces)"
    )
bot.run("x")#token=x
