# proyecto-2import pygame
import sys
import os
import random
from PIL import Image

pygame.init()
os.chdir(os.path.dirname(os.path.abspath(__file__)))

# ── Pantalla completa ─────────────────────────────────────
info  = pygame.display.Info()
ANCHO = info.current_w
ALTO  = info.current_h
pantalla = pygame.display.set_mode((ANCHO, ALTO), pygame.FULLSCREEN)
pygame.display.set_caption("CYBER CITY")
reloj = pygame.time.Clock()

# ── Escala base (diseño en 800x600) ──────────────────────
ESC_X = ANCHO / 800
ESC_Y = ALTO  / 600
def e(x):
    return int(x * ESC_X)
def ey(y):
    return int(y * ESC_Y)

# ── Colores ───────────────────────────────────────────────
NEGRO    = (  0,   0,   0)
BLANCO   = (255, 255, 255)
CYAN     = (  0, 255, 200)
MAGENTA  = (255,  60, 255)
ROJO_NEO = (255,  30,  80)
AMARILLO = (255, 220,   0)
OSCURO   = ( 10,   5,  20)
GRIS     = (120, 120, 140)
VERDE    = ( 50, 255, 100)

# ── Fuentes ───────────────────────────────────────────────
try:
    F_TITULO = pygame.font.Font("PressStart2P.ttf", e(44))
    F_MED    = pygame.font.Font("PressStart2P.ttf", e(13))
    F_SMALL  = pygame.font.Font("PressStart2P.ttf", e(10))
    F_TINY   = pygame.font.Font("PressStart2P.ttf", e(8))
except:
    F_TITULO = pygame.font.SysFont("Arial", e(52), bold=True)
    F_MED    = pygame.font.SysFont("Arial", e(18))
    F_SMALL  = pygame.font.SysFont("Arial", e(14))
    F_TINY   = pygame.font.SysFont("Arial", e(11))

# ── Cargar GIF ────────────────────────────────────────────
def cargar_gif(ruta):
    frames = []
    try:
        gif_pil = Image.open(ruta)
        i = 0
        while True:
            gif_pil.seek(i)
            frame_rgba = gif_pil.convert("RGBA")
            frame_str  = frame_rgba.tobytes()
            sup = pygame.image.fromstring(frame_str, frame_rgba.size, "RGBA")
            sup = pygame.transform.scale(sup, (ANCHO, ALTO))
            frames.append(sup)
            i += 1
    except EOFError:
        pass
    except Exception:
        pass
    return frames if frames else []

frames_gif    = cargar_gif("fondo.gif")
velocidad_gif = 3

# ── Cargar fondos estáticos ───────────────────────────────
def cargar_fondo(nombre):
    try:
        img = pygame.image.load(nombre)
        return pygame.transform.scale(img, (ANCHO, ALTO))
    except:
        sup = pygame.Surface((ANCHO, ALTO))
        sup.fill(OSCURO)
        return sup

# Fondos para cada pantalla
fondo_nombre      = cargar_fondo("fondo_nombre.jpg")       # Pantalla: ingresar nombre
fondo_personajes  = cargar_fondo("fondo_personajes.jpg")   # Pantalla: elegir personajes / batalla
# Fondos por ubicación de batalla (si no existe, usa fondo_personajes como fallback)
fondos_batalla = []
for i in range(5):
    f = cargar_fondo(f"fondo_batalla_{i}.jpg")
    fondos_batalla.append(f)

# ── Leer personajes ───────────────────────────────────────
CARPETA_IMG = "personajes.txt"   # subcarpeta donde estan los PNGs

def leer_personajes():
    import re
    personajes = []
    try:
        with open("datos_personajes.txt", "r", encoding="utf-8") as f:
            lineas = f.readlines()
        for linea in lineas[1:]:  # saltar encabezado
            linea = linea.strip()
            if not linea: continue
            partes = linea.split(",")
            if len(partes) < 5: continue
            nombre = partes[0].strip()
            vida   = int(partes[1].strip())
            atk    = int(partes[2].strip())
            def_   = int(partes[3].strip())
            # Limpiar avatar: extraer solo el nombre del .png (ignora basura extra como "1")
            avatar_raw = partes[4].strip()
            match = re.search(r'[\w\-]+\.png', avatar_raw, re.IGNORECASE)
            nombre_png = match.group(0) if match else avatar_raw
            avatar = os.path.join(CARPETA_IMG, nombre_png)
            personajes.append({
                "nombre": nombre,
                "vida_max": vida,
                "vida": vida,
                "atk": atk,
                "def": def_,
                "avatar": avatar
            })
    except Exception as ex:
        print(f"Error leyendo datos_personajes.txt: {ex}")
    return personajes

TODOS_PERSONAJES = leer_personajes()
print(f"Personajes cargados: {len(TODOS_PERSONAJES)}")
for p in TODOS_PERSONAJES:
    print(p["nombre"])

# ── Cargar imagen de personaje ────────────────────────────
CACHE_IMG = {}
def img_personaje(nombre_archivo, tam):
    key = (nombre_archivo, tam)
    if key in CACHE_IMG:
        return CACHE_IMG[key]

    img = None
    # Intentar cargar con PIL primero (más robusto con cualquier PNG)
    try:
        from PIL import Image as PILImage
        pil_img = PILImage.open(nombre_archivo).convert("RGBA")
        raw = pil_img.tobytes()
        img = pygame.image.fromstring(raw, pil_img.size, "RGBA")
    except Exception as ex1:
        print(f"[PIL] No pudo cargar '{nombre_archivo}': {ex1}")
        # Fallback: pygame directo
        try:
            img = pygame.image.load(nombre_archivo)
            img = img.convert_alpha()
        except Exception as ex2:
            print(f"[pygame] No pudo cargar '{nombre_archivo}': {ex2}")
            img = None

    if img is not None:
        img = pygame.transform.scale(img, (tam, tam))
    else:
        # Placeholder visible con nombre
        img = pygame.Surface((tam, tam), pygame.SRCALPHA)
        pygame.draw.rect(img, (40, 10, 70), (0, 0, tam, tam), border_radius=8)
        pygame.draw.rect(img, (120, 40, 180), (0, 0, tam, tam), 2, border_radius=8)
        nombre_corto = nombre_archivo.replace(".png","").replace(".PNG","")[:6].upper()
        letra = F_TINY.render(nombre_corto, True, CYAN)
        img.blit(letra, letra.get_rect(center=(tam//2, tam//2)))

    CACHE_IMG[key] = img
    return img

# ── Helpers UI ────────────────────────────────────────────
def overlay(alpha=140, color=(5,2,20)):
    sup = pygame.Surface((ANCHO, ALTO), pygame.SRCALPHA)
    sup.fill((*color, alpha))
    pantalla.blit(sup, (0, 0))

def texto_sombra(txt, fuente, color, sombra, cx, cy):
    s = fuente.render(txt, True, sombra)
    sr = s.get_rect(center=(cx+e(3), cy+e(3)))
    pantalla.blit(s, sr)
    t = fuente.render(txt, True, color)
    tr = t.get_rect(center=(cx, cy))
    pantalla.blit(t, tr)

def boton(txt, cx, cy, w, h, color_bg, color_txt, hover=False, fuente=None):
    if fuente is None: fuente = F_SMALL
    rect = pygame.Rect(cx - w//2, cy - h//2, w, h)
    pygame.draw.rect(pantalla, color_bg, rect, border_radius=e(6))
    borde = CYAN if hover else (80, 80, 100)
    grosor = e(3) if hover else e(1)
    pygame.draw.rect(pantalla, borde, rect, grosor, border_radius=e(6))
    t = fuente.render(txt, True, color_txt)
    pantalla.blit(t, t.get_rect(center=rect.center))
    return rect

def barra_vida(x, y, w, h, actual, maximo, color):
    pygame.draw.rect(pantalla, (40, 20, 40), (x, y, w, h), border_radius=4)
    if maximo > 0:
        llen = int(w * actual / maximo)
        pygame.draw.rect(pantalla, color, (x, y, llen, h), border_radius=4)
    pygame.draw.rect(pantalla, GRIS, (x, y, w, h), 1, border_radius=4)

def fondo_gif_frame(frame_actual):
    if frames_gif:
        pantalla.blit(frames_gif[frame_actual], (0, 0))
    else:
        pantalla.fill(OSCURO)

# ════════════════════════════════════════════════════════════
#  PANTALLA ABOUT
# ════════════════════════════════════════════════════════════
def pantalla_about():
    while True:
        pantalla.blit(fondo_nombre, (0, 0))
        overlay(180, (5, 2, 20))

        texto_sombra("ABOUT", F_TITULO, CYAN, (0, 60, 80), ANCHO//2, ey(80))

        lineas = [
            "CYBER CITY - Juego de Batallas",
            "",
            "Un juego de estrategia por turnos donde",
            "el jugador elige 3 personajes para",
            "enfrentarse al Hollow en 5 ubicaciones.",
            "",
            "Mecanica: ATK - DEF = Dano (min 1)",
            "",
            "El Hollow actua de forma aleatoria.",
            "Gana quien capture todos los personajes",
            "del oponente.",
            "",
            "Proyecto de clase - 2026",
        ]
        for i, linea in enumerate(lineas):
            color = AMARILLO if i == 0 else (CYAN if linea == "" else BLANCO)
            t = F_TINY.render(linea, True, color)
            pantalla.blit(t, t.get_rect(center=(ANCHO//2, ey(160 + i*28))))

        mouse = pygame.mouse.get_pos()
        btn = boton("< VOLVER", ANCHO//2, ey(540), e(200), e(44),
                    (20,5,40), MAGENTA, hover=pygame.Rect(ANCHO//2-e(100), ey(518), e(200), e(44)).collidepoint(mouse))

        for ev in pygame.event.get():
            if ev.type == pygame.QUIT: pygame.quit(); sys.exit()
            if ev.type == pygame.KEYDOWN and ev.key == pygame.K_ESCAPE: return
            if ev.type == pygame.MOUSEBUTTONDOWN:
                if btn.collidepoint(ev.pos): return

        pygame.display.flip()
        reloj.tick(60)

# ════════════════════════════════════════════════════════════
#  PASO 1 — NOMBRE E INICIO
# ════════════════════════════════════════════════════════════
def pantalla_paso1_nombre():
    """Pantalla de bienvenida: solo nombre + botones About e Iniciar."""
    parpadeo     = 0
    frame_actual = 0
    tick_gif     = 0
    nombre       = ""
    activo       = False
    error_msg    = ""

    caja_nombre = pygame.Rect(ANCHO//2 - e(200), ALTO//2 - e(22), e(400), e(44))

    while True:
        parpadeo += 1
        mouse = pygame.mouse.get_pos()

        # Fondo: gif o fondo_nombre
        if frames_gif:
            fondo_gif_frame(frame_actual)
            tick_gif += 1
            if tick_gif >= velocidad_gif:
                tick_gif = 0
                frame_actual = (frame_actual + 1) % len(frames_gif)
            overlay(140)
        else:
            pantalla.blit(fondo_nombre, (0, 0))
            overlay(120)

        # Título
        texto_sombra("CYBER CITY", F_TITULO, MAGENTA, (80,0,80), ANCHO//2, ey(120))

        # Subtítulo
        sub = F_MED.render("Un juego de batallas por turnos", True, CYAN)
        pantalla.blit(sub, sub.get_rect(center=(ANCHO//2, ey(190))))

        # Label nombre
        lbl = F_SMALL.render("INGRESA TU NOMBRE:", True, CYAN)
        pantalla.blit(lbl, lbl.get_rect(center=(ANCHO//2, ALTO//2 - e(52))))

        # Caja de texto
        color_caja = CYAN if activo else (100, 50, 150)
        pygame.draw.rect(pantalla, (15, 5, 30), caja_nombre, border_radius=e(8))
        pygame.draw.rect(pantalla, color_caja, caja_nombre, e(2), border_radius=e(8))
        cursor = "|" if (parpadeo % 60 < 30 and activo) else ""
        tn = F_MED.render(nombre + cursor, True, BLANCO)
        pantalla.blit(tn, tn.get_rect(center=caja_nombre.center))

        # Error
        if error_msg:
            te = F_TINY.render(error_msg, True, ROJO_NEO)
            pantalla.blit(te, te.get_rect(center=(ANCHO//2, ALTO//2 + e(40))))

        # Botones
        btn_about = boton("ABOUT", ANCHO//2 - e(140), ey(480), e(220), e(46),
                          (10,5,30), GRIS,
                          hover=pygame.Rect(ANCHO//2-e(250), ey(457), e(220), e(46)).collidepoint(mouse))
        btn_ini   = boton("INICIAR >", ANCHO//2 + e(140), ey(480), e(220), e(46),
                          (20,5,40), MAGENTA,
                          hover=pygame.Rect(ANCHO//2+e(30), ey(457), e(220), e(46)).collidepoint(mouse))

        # Texto de pista
        hint = F_TINY.render("Presiona ENTER para continuar", True, GRIS)
        pantalla.blit(hint, hint.get_rect(center=(ANCHO//2, ey(540))))

        for ev in pygame.event.get():
            if ev.type == pygame.QUIT: pygame.quit(); sys.exit()
            if ev.type == pygame.KEYDOWN:
                if ev.key == pygame.K_ESCAPE: pygame.quit(); sys.exit()
                if ev.key == pygame.K_RETURN:
                    if nombre.strip() == "":
                        error_msg = "Debes ingresar tu nombre!"
                    else:
                        return nombre.strip()
                if activo:
                    if ev.key == pygame.K_BACKSPACE:
                        nombre = nombre[:-1]; error_msg = ""
                    elif len(nombre) < 14:
                        nombre += ev.unicode; error_msg = ""
            if ev.type == pygame.MOUSEBUTTONDOWN:
                activo = caja_nombre.collidepoint(ev.pos)
                if btn_about.collidepoint(ev.pos):
                    pantalla_about()
                if btn_ini.collidepoint(ev.pos):
                    if nombre.strip() == "":
                        error_msg = "Debes ingresar tu nombre!"
                    else:
                        return nombre.strip()

        pygame.display.flip()
        reloj.tick(60)

# ════════════════════════════════════════════════════════════
#  PASO 2 — ELEGIR PERSONAJES
# ════════════════════════════════════════════════════════════
def pantalla_paso2_personajes(nombre_jugador):
    """Pantalla para elegir 3 personajes y avatar."""
    seleccionados = []
    COLORES_AVATAR = [(200,80,200), (80,200,200), (200,200,80)]
    avatar_sel    = 0
    error_msg     = ""

    while True:
        mouse = pygame.mouse.get_pos()

        # Fondo personajes
        pantalla.blit(fondo_personajes, (0, 0))
        overlay(140)

        # Título
        texto_sombra("ELIGE TU EQUIPO", F_MED, CYAN, (0,60,80), ANCHO//2, ey(28))
        t_jug = F_TINY.render(f"Jugador: {nombre_jugador}", True, AMARILLO)
        pantalla.blit(t_jug, t_jug.get_rect(center=(ANCHO//2, ey(52))))

        # Instrucción
        t_inst = F_TINY.render(f"Selecciona 3 personajes ({len(seleccionados)}/3):", True, MAGENTA)
        pantalla.blit(t_inst, t_inst.get_rect(midleft=(e(20), ey(72))))

        # ── Grid de personajes ──
        COLS    = 5
        card_w  = e(138)
        card_h  = ey(130)
        gap_x   = e(10)
        gap_y   = ey(8)
        total_w = COLS * card_w + (COLS - 1) * gap_x
        start_x = (ANCHO - total_w) // 2
        start_y = ey(86)

        card_rects = []
        for i, p in enumerate(TODOS_PERSONAJES):
            col  = i % COLS
            fila = i // COLS
            cx   = start_x + col * (card_w + gap_x)
            cy   = start_y + fila * (card_h + gap_y)
            rect = pygame.Rect(cx, cy, card_w, card_h)
            card_rects.append(rect)

            es_sel   = i in seleccionados
            hover_c  = rect.collidepoint(mouse)

            # Fondo tarjeta
            bg_col = (35, 10, 60) if es_sel else (10, 4, 22)
            pygame.draw.rect(pantalla, bg_col, rect, border_radius=e(8))
            borde_c = CYAN if es_sel else (MAGENTA if hover_c else (50, 20, 70))
            grosor  = e(3) if es_sel else (e(2) if hover_c else 1)
            pygame.draw.rect(pantalla, borde_c, rect, grosor, border_radius=e(8))

            # Imagen del personaje (grande y centrada en la tarjeta)
            av_tam  = e(72)
            av_img  = img_personaje(p["avatar"], av_tam)
            av_rect = av_img.get_rect(center=(cx + card_w//2, cy + ey(44)))
            pantalla.blit(av_img, av_rect)

            # Nombre
            nombre_p = F_TINY.render(p["nombre"][:10], True, CYAN if es_sel else BLANCO)
            pantalla.blit(nombre_p, nombre_p.get_rect(center=(cx + card_w//2, cy + card_h - ey(36))))

            # Stats
            stats = F_TINY.render(f"HP:{p['vida_max']} A:{p['atk']} D:{p['def']}", True, GRIS)
            pantalla.blit(stats, stats.get_rect(center=(cx + card_w//2, cy + card_h - ey(18))))

            # Badge de selección
            if es_sel:
                num_sel = seleccionados.index(i) + 1
                badge_txt = F_TINY.render(str(num_sel), True, NEGRO)
                br = badge_txt.get_rect(center=(cx + card_w - e(12), cy + e(12)))
                pygame.draw.circle(pantalla, CYAN, br.center, e(10))
                pantalla.blit(badge_txt, br)

        # ── Sección avatar ──
        av_base_y = ey(390)
        t_av = F_TINY.render("ELIGE TU AVATAR:", True, CYAN)
        pantalla.blit(t_av, t_av.get_rect(midleft=(e(20), av_base_y)))

        av_rects = []
        av_tam_sel = e(54)
        total_av_w = 3 * av_tam_sel + 2 * e(20)
        av_start_x = (ANCHO - total_av_w) // 2
        for i in range(3):
            ax = av_start_x + i * (av_tam_sel + e(20))
            ay = av_base_y + e(16)
            ar = pygame.Rect(ax, ay, av_tam_sel, av_tam_sel)
            av_rects.append(ar)
            es_sel_av = (i == avatar_sel)
            pygame.draw.rect(pantalla, COLORES_AVATAR[i], ar, border_radius=e(8))
            borde_av = AMARILLO if es_sel_av else (60, 20, 80)
            pygame.draw.rect(pantalla, borde_av, ar, e(3) if es_sel_av else 1, border_radius=e(8))
            num_av = F_SMALL.render(str(i+1), True, NEGRO)
            pantalla.blit(num_av, num_av.get_rect(center=ar.center))

        # Preview del equipo seleccionado
        t_prev = F_TINY.render("EQUIPO:", True, AMARILLO)
        pantalla.blit(t_prev, t_prev.get_rect(midleft=(ANCHO//2 + e(20), av_base_y)))
        for k, idx_sel in enumerate(seleccionados):
            p_sel = TODOS_PERSONAJES[idx_sel]
            mini  = img_personaje(p_sel["avatar"], e(44))
            mx    = ANCHO//2 + e(20) + k * e(54)
            my    = av_base_y + e(14)
            pantalla.blit(mini, (mx, my))
            nm = F_TINY.render(p_sel["nombre"][:6], True, CYAN)
            pantalla.blit(nm, nm.get_rect(center=(mx + e(22), av_base_y + e(64))))

        # Error
        if error_msg:
            te = F_SMALL.render(error_msg, True, ROJO_NEO)
            pantalla.blit(te, te.get_rect(center=(ANCHO//2, ey(472))))

        # Botones
        btn_volver = boton("< VOLVER", e(110), ey(530), e(180), e(44),
                           (10,5,30), GRIS,
                           hover=pygame.Rect(e(20), ey(508), e(180), e(44)).collidepoint(mouse))
        btn_ok = boton("CONFIRMAR EQUIPO >", ANCHO - e(170), ey(530), e(290), e(44),
                       (20,5,40), MAGENTA,
                       hover=pygame.Rect(ANCHO-e(315), ey(508), e(290), e(44)).collidepoint(mouse))

        for ev in pygame.event.get():
            if ev.type == pygame.QUIT: pygame.quit(); sys.exit()
            if ev.type == pygame.KEYDOWN and ev.key == pygame.K_ESCAPE:
                return None, 0  # volver a paso 1

            if ev.type == pygame.MOUSEBUTTONDOWN:
                # tarjeta personaje
                for i, rect in enumerate(card_rects):
                    if rect.collidepoint(ev.pos):
                        if i in seleccionados:
                            seleccionados.remove(i)
                        elif len(seleccionados) < 3:
                            seleccionados.append(i)
                        error_msg = ""

                # avatar
                for i, ar in enumerate(av_rects):
                    if ar.collidepoint(ev.pos):
                        avatar_sel = i

                if btn_volver.collidepoint(ev.pos):
                    return None, 0

                if btn_ok.collidepoint(ev.pos):
                    if len(seleccionados) < 3:
                        error_msg = f"Selecciona 3 personajes! ({len(seleccionados)}/3)"
                    else:
                        equipo = [dict(TODOS_PERSONAJES[i]) for i in seleccionados]
                        for p in equipo:
                            p["vida"] = p["vida_max"]
                        return equipo, avatar_sel

        pygame.display.flip()
        reloj.tick(60)

# ════════════════════════════════════════════════════════════
#  PANTALLA MAPA
# ════════════════════════════════════════════════════════════
UBICACIONES  = ["DISTRITO NEON", "PUERTO CYBER", "ZONA GLITCH", "TORRE CORE", "NEXO FINAL"]
COLORES_UBI  = [(80,0,200), (0,150,200), (200,50,50), (50,200,100), (200,150,0)]

def pantalla_mapa(nombre_jugador, ubicacion_actual, victorias):
    while True:
        mouse = pygame.mouse.get_pos()
        pantalla.fill(OSCURO)
        overlay(120, (5,2,20))

        texto_sombra("MAPA CYBER CITY", F_MED, CYAN, (0,60,80), ANCHO//2, ey(40))
        t_jug = F_TINY.render(f"JUGADOR: {nombre_jugador}   VICTORIAS: {victorias}/5", True, AMARILLO)
        pantalla.blit(t_jug, t_jug.get_rect(center=(ANCHO//2, ey(70))))

        nodos = []
        for i in range(5):
            nx = int(ANCHO * (i+1) / 6)
            ny = ALTO // 2
            nodos.append((nx, ny))

        for i in range(4):
            color_linea = CYAN if i < ubicacion_actual else GRIS
            pygame.draw.line(pantalla, color_linea, nodos[i], nodos[i+1], e(3))

        ubi_rects = []
        for i, (nx, ny) in enumerate(nodos):
            radio      = e(40)
            completado = i < ubicacion_actual
            actual     = i == ubicacion_actual
            bloqueado  = i > ubicacion_actual

            color_circulo = COLORES_UBI[i] if not bloqueado else (40,20,60)
            pygame.draw.circle(pantalla, color_circulo, (nx, ny), radio)
            borde_c  = AMARILLO if actual else (CYAN if completado else GRIS)
            grosor_b = e(4) if actual else e(2)
            pygame.draw.circle(pantalla, borde_c, (nx, ny), radio, grosor_b)

            if completado:
                t_ok = F_TINY.render("OK", True, VERDE)
                pantalla.blit(t_ok, t_ok.get_rect(center=(nx, ny)))
            elif actual:
                t_act = F_TINY.render("!", True, AMARILLO)
                pantalla.blit(t_act, t_act.get_rect(center=(nx, ny)))
            else:
                t_blk = F_TINY.render("?", True, GRIS)
                pantalla.blit(t_blk, t_blk.get_rect(center=(nx, ny)))

            nombre_ubi = F_TINY.render(UBICACIONES[i], True, BLANCO if not bloqueado else GRIS)
            pantalla.blit(nombre_ubi, nombre_ubi.get_rect(center=(nx, ny + e(58))))

            rect_nodo = pygame.Rect(nx - radio, ny - radio, radio*2, radio*2)
            ubi_rects.append(rect_nodo)

        btn_batalla = None
        if ubicacion_actual < 5:
            btn_batalla = boton(f"IR A {UBICACIONES[ubicacion_actual]} >",
                                ANCHO//2, ey(540), e(320), e(44),
                                (20,5,40), MAGENTA,
                                hover=pygame.Rect(ANCHO//2-e(160),ey(518),e(320),e(44)).collidepoint(mouse))

        for ev in pygame.event.get():
            if ev.type == pygame.QUIT: pygame.quit(); sys.exit()
            if ev.type == pygame.KEYDOWN and ev.key == pygame.K_ESCAPE:
                pygame.quit(); sys.exit()
            if ev.type == pygame.MOUSEBUTTONDOWN:
                if btn_batalla and btn_batalla.collidepoint(ev.pos):
                    return

        pygame.display.flip()
        reloj.tick(60)

# ════════════════════════════════════════════════════════════
#  PANTALLA BATALLA
# ════════════════════════════════════════════════════════════
def calcular_dano(atacante, defensor):
    return max(1, atacante["atk"] - defensor["def"])

def crear_hollow(ubicacion_idx):
    pool  = random.sample(TODOS_PERSONAJES, 3)
    equipo = []
    for p in pool:
        pc = dict(p)
        factor = 1.0 + ubicacion_idx * 0.1
        pc["vida_max"] = int(p["vida_max"] * factor)
        pc["vida"]     = pc["vida_max"]
        pc["atk"]      = int(p["atk"] * factor)
        equipo.append(pc)
    return equipo

def pantalla_batalla(nombre_jugador, equipo_jugador, ubicacion_idx, puntaje_jugador):
    equipo_hollow  = crear_hollow(ubicacion_idx)
    idx_jug        = 0
    idx_hollow     = 0
    puntaje_hollow = 0
    turno          = "jugador"
    log            = []
    tick_auto      = 0
    fin            = None

    # Fondo de batalla según ubicación
    fondo_bat = fondos_batalla[ubicacion_idx] if ubicacion_idx < len(fondos_batalla) else fondo_personajes

    def agregar_log(msg):
        log.append(msg)
        if len(log) > 6: log.pop(0)

    while True:
        mouse = pygame.mouse.get_pos()
        tick_auto += 1

        pantalla.blit(fondo_bat, (0, 0))
        overlay(130, (10, 0, 5))

        # Cabecera
        t_ubi = F_MED.render(f">> {UBICACIONES[ubicacion_idx]} <<", True, AMARILLO)
        pantalla.blit(t_ubi, t_ubi.get_rect(center=(ANCHO//2, ey(22))))

        # ── Panel jugador (izquierda) ──
        pj     = equipo_jugador[idx_jug] if idx_jug < len(equipo_jugador) else None
        px_jug = e(180)
        py_char = ey(120)

        t_jug_label = F_TINY.render(f"{nombre_jugador}  PTS:{puntaje_jugador}", True, CYAN)
        pantalla.blit(t_jug_label, t_jug_label.get_rect(midleft=(e(20), ey(48))))

        if pj:
            av_img = img_personaje(pj["avatar"], e(110))
            pantalla.blit(av_img, av_img.get_rect(center=(px_jug, py_char)))
            t_nom = F_SMALL.render(pj["nombre"], True, CYAN)
            pantalla.blit(t_nom, t_nom.get_rect(center=(px_jug, py_char + e(70))))
            barra_vida(px_jug-e(70), py_char+e(84), e(140), e(12),
                       pj["vida"], pj["vida_max"], VERDE)
            t_hp = F_TINY.render(f"{pj['vida']}/{pj['vida_max']}", True, BLANCO)
            pantalla.blit(t_hp, t_hp.get_rect(center=(px_jug, py_char+e(100))))
            t_stats = F_TINY.render(f"ATK:{pj['atk']} DEF:{pj['def']}", True, GRIS)
            pantalla.blit(t_stats, t_stats.get_rect(center=(px_jug, py_char+e(114))))

        for i, p in enumerate(equipo_jugador):
            if i == idx_jug: continue
            mini   = img_personaje(p["avatar"], e(36))
            px_mini = e(20) + i*e(44)
            py_mini = ey(240)
            pantalla.blit(mini, (px_mini, py_mini))
            if p["vida"] <= 0:
                sup_muerto = pygame.Surface((e(36), e(36)), pygame.SRCALPHA)
                sup_muerto.fill((0, 0, 0, 160))
                pantalla.blit(sup_muerto, (px_mini, py_mini))
                t_x = F_TINY.render("X", True, ROJO_NEO)
                pantalla.blit(t_x, t_x.get_rect(center=(px_mini+e(18), py_mini+e(18))))

        # ── Panel hollow (derecha) ──
        ph     = equipo_hollow[idx_hollow] if idx_hollow < len(equipo_hollow) else None
        px_hol = ANCHO - e(180)

        t_hol_label = F_TINY.render(f"HOLLOW  PTS:{puntaje_hollow}", True, ROJO_NEO)
        pantalla.blit(t_hol_label, t_hol_label.get_rect(midright=(ANCHO-e(20), ey(48))))

        if ph:
            av_img_h = img_personaje(ph["avatar"], e(110))
            av_flip  = pygame.transform.flip(av_img_h, True, False)
            pantalla.blit(av_flip, av_flip.get_rect(center=(px_hol, py_char)))
            t_nom_h = F_SMALL.render(ph["nombre"], True, ROJO_NEO)
            pantalla.blit(t_nom_h, t_nom_h.get_rect(center=(px_hol, py_char+e(70))))
            barra_vida(px_hol-e(70), py_char+e(84), e(140), e(12),
                       ph["vida"], ph["vida_max"], ROJO_NEO)
            t_hp_h = F_TINY.render(f"{ph['vida']}/{ph['vida_max']}", True, BLANCO)
            pantalla.blit(t_hp_h, t_hp_h.get_rect(center=(px_hol, py_char+e(100))))
            t_stats_h = F_TINY.render(f"ATK:{ph['atk']} DEF:{ph['def']}", True, GRIS)
            pantalla.blit(t_stats_h, t_stats_h.get_rect(center=(px_hol, py_char+e(114))))

        for i, p in enumerate(equipo_hollow):
            if i == idx_hollow: continue
            mini    = img_personaje(p["avatar"], e(36))
            px_mini = ANCHO - e(20) - (i+1)*e(44)
            py_mini = ey(240)
            pantalla.blit(mini, (px_mini, py_mini))
            if p["vida"] <= 0:
                sup_m = pygame.Surface((e(36), e(36)), pygame.SRCALPHA)
                sup_m.fill((0, 0, 0, 160))
                pantalla.blit(sup_m, (px_mini, py_mini))
                t_x = F_TINY.render("X", True, ROJO_NEO)
                pantalla.blit(t_x, t_x.get_rect(center=(px_mini+e(18), py_mini+e(18))))

        # VS
        texto_sombra("VS", F_MED, AMARILLO, (80,60,0), ANCHO//2, ey(140))

        # Log
        log_y    = ey(290)
        log_rect = pygame.Rect(ANCHO//2 - e(220), log_y, e(440), e(120))
        pygame.draw.rect(pantalla, (10, 5, 20), log_rect, border_radius=e(6))
        pygame.draw.rect(pantalla, (60, 30, 80), log_rect, 1, border_radius=e(6))
        for i, msg in enumerate(log[-5:]):
            color_log = AMARILLO if i == len(log[-5:])-1 else GRIS
            tl = F_TINY.render(msg, True, color_log)
            pantalla.blit(tl, tl.get_rect(midleft=(log_rect.x+e(8), log_y + e(12) + i*e(20))))

        # Turno hollow automático
        if turno == "hollow" and not fin and tick_auto > 80:
            tick_auto = 0
            if ph and pj:
                accion = random.choice(["atacar","atacar","atacar","defender"])
                if accion == "atacar":
                    dano = calcular_dano(ph, pj)
                    pj["vida"] = max(0, pj["vida"] - dano)
                    agregar_log(f"HOLLOW ataca! -{dano} HP a {pj['nombre']}")
                    if pj["vida"] <= 0:
                        agregar_log(f"{pj['nombre']} fue derrotado!")
                        puntaje_hollow += 1
                        vivos_jug = [i for i,p in enumerate(equipo_jugador) if p["vida"]>0 and i!=idx_jug]
                        todos_muertos = all(p["vida"]<=0 for i,p in enumerate(equipo_jugador) if i!=idx_jug)
                        if todos_muertos:
                            fin = "hollow"
                        else:
                            idx_jug = vivos_jug[0] if vivos_jug else idx_jug
                else:
                    agregar_log("HOLLOW se defiende!")
            turno = "jugador"

        # Botones acción jugador
        btn_atk = btn_def = btn_rend = None
        if turno == "jugador" and not fin:
            btn_atk  = boton("ATACAR",   ANCHO//2 - e(160), ey(450), e(140), e(42), (30,5,50),  MAGENTA,
                             hover=pygame.Rect(ANCHO//2-e(230), ey(429), e(140), e(42)).collidepoint(mouse))
            btn_def  = boton("DEFENDER", ANCHO//2,           ey(450), e(140), e(42), (5,20,40),  CYAN,
                             hover=pygame.Rect(ANCHO//2-e(70),  ey(429), e(140), e(42)).collidepoint(mouse))
            btn_rend = boton("RENDIRSE", ANCHO//2 + e(160),  ey(450), e(140), e(42), (40,5,5),   ROJO_NEO,
                             hover=pygame.Rect(ANCHO//2+e(90),  ey(429), e(140), e(42)).collidepoint(mouse))

        # Pantalla de fin
        if fin:
            sup_fin = pygame.Surface((ANCHO, ALTO), pygame.SRCALPHA)
            sup_fin.fill((0, 0, 0, 160))
            pantalla.blit(sup_fin, (0, 0))
            if fin == "jugador":
                texto_sombra("VICTORIA!", F_TITULO, AMARILLO, (80,60,0), ANCHO//2, ALTO//2-ey(40))
                texto_sombra(f"Hollow derrotado en {UBICACIONES[ubicacion_idx]}", F_MED, CYAN, (0,60,80), ANCHO//2, ALTO//2+ey(20))
            else:
                texto_sombra("DERROTA", F_TITULO, ROJO_NEO, (80,0,0), ANCHO//2, ALTO//2-ey(40))
                texto_sombra("El Hollow te venció...", F_MED, GRIS, (40,40,40), ANCHO//2, ALTO//2+ey(20))

            btn_cont = boton("CONTINUAR >", ANCHO//2, ALTO//2+ey(80), e(260), e(48),
                             (20,5,40), MAGENTA,
                             hover=pygame.Rect(ANCHO//2-e(130), ALTO//2+ey(56), e(260), e(48)).collidepoint(mouse))

            for ev in pygame.event.get():
                if ev.type == pygame.QUIT: pygame.quit(); sys.exit()
                if ev.type == pygame.MOUSEBUTTONDOWN:
                    if btn_cont.collidepoint(ev.pos):
                        return fin == "jugador", puntaje_jugador
            pygame.display.flip()
            reloj.tick(60)
            continue

        # Eventos jugador
        for ev in pygame.event.get():
            if ev.type == pygame.QUIT: pygame.quit(); sys.exit()
            if ev.type == pygame.KEYDOWN and ev.key == pygame.K_ESCAPE:
                return False, puntaje_jugador

            if ev.type == pygame.MOUSEBUTTONDOWN and turno == "jugador":
                if btn_atk and btn_atk.collidepoint(ev.pos) and ph and pj:
                    dano = calcular_dano(pj, ph)
                    ph["vida"] = max(0, ph["vida"] - dano)
                    agregar_log(f"{pj['nombre']} ataca! -{dano} HP a {ph['nombre']}")
                    if ph["vida"] <= 0:
                        agregar_log(f"{ph['nombre']} capturado!")
                        puntaje_jugador += 1
                        vivos_hol = [i for i,p in enumerate(equipo_hollow) if p["vida"]>0 and i!=idx_hollow]
                        todos_hol = all(p["vida"]<=0 for i,p in enumerate(equipo_hollow) if i!=idx_hollow)
                        if todos_hol:
                            fin = "jugador"
                        else:
                            idx_hollow = vivos_hol[0] if vivos_hol else idx_hollow
                    turno = "hollow"
                    tick_auto = 0

                elif btn_def and btn_def.collidepoint(ev.pos):
                    agregar_log(f"{pj['nombre']} se defiende!")
                    turno = "hollow"
                    tick_auto = 0

                elif btn_rend and btn_rend.collidepoint(ev.pos):
                    fin = "hollow"

        pygame.display.flip()
        reloj.tick(60)

# ════════════════════════════════════════════════════════════
#  PANTALLA FIN
# ════════════════════════════════════════════════════════════
def pantalla_fin(nombre, victorias, puntaje):
    while True:
        mouse = pygame.mouse.get_pos()
        pantalla.fill(OSCURO)
        overlay(160)

        if victorias >= 5:
            texto_sombra("FELICITACIONES!", F_TITULO, AMARILLO, (80,60,0), ANCHO//2, ey(160))
            texto_sombra("Derrotaste al Hollow en todas", F_MED, CYAN, (0,60,80), ANCHO//2, ey(240))
            texto_sombra("las ubicaciones de Cyber City!", F_MED, CYAN, (0,60,80), ANCHO//2, ey(270))
        else:
            texto_sombra("GAME OVER", F_TITULO, ROJO_NEO, (80,0,0), ANCHO//2, ey(160))
            texto_sombra("El Hollow domina Cyber City...", F_MED, GRIS, (40,40,40), ANCHO//2, ey(240))

        t_res = F_MED.render(f"JUGADOR: {nombre}", True, BLANCO)
        pantalla.blit(t_res, t_res.get_rect(center=(ANCHO//2, ey(320))))
        t_pts = F_MED.render(f"PUNTAJE FINAL: {puntaje}", True, AMARILLO)
        pantalla.blit(t_pts, t_pts.get_rect(center=(ANCHO//2, ey(360))))
        t_vic = F_MED.render(f"UBICACIONES COMPLETADAS: {victorias}/5", True, CYAN)
        pantalla.blit(t_vic, t_vic.get_rect(center=(ANCHO//2, ey(400))))

        btn_salir     = boton("SALIR",          ANCHO//2 - e(130), ey(490), e(210), e(46),
                              (40,5,5), ROJO_NEO,
                              hover=pygame.Rect(ANCHO//2-e(235), ey(467), e(210), e(46)).collidepoint(mouse))
        btn_reiniciar = boton("JUGAR DE NUEVO", ANCHO//2 + e(130), ey(490), e(240), e(46),
                              (20,5,40), MAGENTA,
                              hover=pygame.Rect(ANCHO//2+e(10),  ey(467), e(240), e(46)).collidepoint(mouse))

        for ev in pygame.event.get():
            if ev.type == pygame.QUIT: pygame.quit(); sys.exit()
            if ev.type == pygame.MOUSEBUTTONDOWN:
                if btn_salir.collidepoint(ev.pos):
                    pygame.quit(); sys.exit()
                if btn_reiniciar.collidepoint(ev.pos):
                    return True
        pygame.display.flip()
        reloj.tick(60)

# ════════════════════════════════════════════════════════════
#  FLUJO PRINCIPAL
# ════════════════════════════════════════════════════════════
while True:
    # ── PASO 1: nombre ──
    nombre_jugador = None
    while nombre_jugador is None:
        nombre_jugador = pantalla_paso1_nombre()

    # ── PASO 2: elegir personajes (con opción de volver) ──
    equipo_jugador = None
    while equipo_jugador is None:
        equipo_jugador, avatar_sel = pantalla_paso2_personajes(nombre_jugador)
        if equipo_jugador is None:
            # el jugador quiso volver al paso 1
            nombre_jugador = None
            while nombre_jugador is None:
                nombre_jugador = pantalla_paso1_nombre()

    # ── BUCLE DE JUEGO ──
    ubicacion_actual = 0
    puntaje_jugador  = 0
    victorias        = 0
    jugando          = True

    while jugando and ubicacion_actual < 5:
        pantalla_mapa(nombre_jugador, ubicacion_actual, victorias)
        victoria, puntaje_jugador = pantalla_batalla(
            nombre_jugador, equipo_jugador, ubicacion_actual, puntaje_jugador
        )
        if victoria:
            victorias        += 1
            ubicacion_actual += 1
            for p in equipo_jugador:
                p["vida"] = p["vida_max"]
        else:
            jugando = False

    reiniciar = pantalla_fin(nombre_jugador, victorias, puntaje_jugador)
    if not reiniciar:
        break
