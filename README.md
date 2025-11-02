#!/usr/bin/env python3
# File: product_poster.py
# Generate clean IG-ready product posters (1:1, 4:5, 9:16) with gradient bg, soft shadow, optional reflection, price badge, logo.

import argparse, os
from typing import Tuple, List, Optional
from PIL import Image, ImageDraw, ImageFont, ImageFilter

# Optional RTL shaping (safe if unavailable)
def shape_rtl(text: str) -> str:
    try:
        import arabic_reshaper
        from bidi.algorithm import get_display
        return get_display(arabic_reshaper.reshape(text))
    except Exception:
        return text

def load_font(path: Optional[str], size: int) -> ImageFont.FreeTypeFont:
    if path and os.path.exists(path):
        try: return ImageFont.truetype(path, size=size)
        except Exception: pass
    for cand in ["arial.ttf","Arial.ttf","DejaVuSans.ttf"]:
        try: return ImageFont.truetype(cand, size=size)
        except Exception: continue
    return ImageFont.load_default()

def parse_color(c: str) -> Tuple[int,int,int]:
    c = c.strip().lstrip("#")
    if len(c)==3: c = "".join([ch*2 for ch in c])
    return tuple(int(c[i:i+2],16) for i in (0,2,4))

def gradient(size: Tuple[int,int], colors: List[Tuple[int,int,int]], vertical=True) -> Image.Image:
    w,h = size
    base = Image.new("RGB", size, colors[0])
    top = Image.new("RGB", size, colors[-1])
    mask = Image.new("L", size)
    d = ImageDraw.Draw(mask)
    steps = h if vertical else w
    for i in range(steps):
        val = int(255 * i / max(1, steps-1))
        if vertical: d.line([(0,i),(w,i)], fill=val)
        else: d.line([(i,0),(i,h)], fill=val)
    return Image.composite(top, base, mask)

def fit_contains(img: Image.Image, target: Tuple[int,int], pad: int) -> Image.Image:
    W,H = target
    ratio = min((W-2*pad)/img.width, (H-2*pad)/img.height)
    nw, nh = max(1,int(img.width*ratio)), max(1,int(img.height*ratio))
    return img.resize((nw,nh), Image.LANCZOS)

def soft_shadow_from_alpha(prod: Image.Image, blur: int=35, spread: int=4, y_offset: int=16, opacity: int=180) -> Image.Image:
    # Build shadow from alpha channel (if exists)
    if prod.mode != "RGBA": prod = prod.convert("RGBA")
    alpha = prod.split()[-1]
    # Expand (spread) then blur
    shadow = alpha
    if spread>0:
        shadow = shadow.filter(ImageFilter.MaxFilter(spread*2+1))
    if blur>0:
        shadow = shadow.filter(ImageFilter.GaussianBlur(blur))
    # Tint to black with given opacity
    sh_rgba = Image.new("RGBA", prod.size, (0,0,0,0))
    sh_rgba.putalpha(shadow.point(lambda p: int(p * (opacity/255))))
    # Offset on Y
    canvas = Image.new("RGBA", (prod.width, prod.height + y_offset), (0,0,0,0))
    canvas.alpha_composite(sh_rgba, (0, y_offset))
    return canvas

def add_reflection(prod: Image.Image, alpha: int=90, fade: int=220) -> Image.Image:
    if prod.mode != "RGBA": prod = prod.convert("RGBA")
    refl = prod.transpose(Image.FLIP_TOP_BOTTOM)
    # vertical alpha gradient
    w,h = refl.size
    mask = Image.new("L", (w,h))
    d = ImageDraw.Draw(mask)
    for y in range(h):
        val = max(0, alpha - int((alpha * y)/max(1,h-1)))
        d.line([(0,y),(w,y)], fill=val)
    refl.putalpha(mask)
    out = Image.new("RGBA", (w, h + int(h*0.45)), (0,0,0,0))
    out.alpha_composite(prod, (0,0))
    out.alpha_composite(refl, (0,h))
    return out

def rounded_rect(draw: ImageDraw.ImageDraw, xy, radius, fill, outline=None, width=1):
    draw.rounded_rectangle(xy, radius=radius, fill=fill, outline=outline, width=width)

def draw_text_center(img: Image.Image, text: str, font: ImageFont.ImageFont, fill, y_center: int, max_w: int, rtl: bool=False, spacing: float=1.2):
    draw = ImageDraw.Draw(img)
    text = shape_rtl(text) if rtl else text
    # wrap
    words = text.split(" ")
    lines, line = [], ""
    for w in words:
        test = (line+" "+w).strip()
        if draw.textlength(test, font=font) <= max_w:
            line = test
        else:
            if line: lines.append(line)
            line = w
    if line: lines.append(line)
    # measure
    heights = [font.getbbox(ln)[3]-font.getbbox(ln)[1] for ln in lines] or [font.size]
    total_h = int(sum(heights) + (len(lines)-1)*(heights[0]*(spacing-1)))
    y = y_center - total_h//2
    for ln in lines:
        w = draw.textlength(ln, font=font)
        x = img.width//2 - int(w//2)
        draw.text((x,y), ln, font=font, fill=fill)
        y += int(font.size*spacing)

def place_logo(canvas: Image.Image, logo_path: Optional[str], corner: str, scale: float, margin: int):
    if not logo_path or not os.path.exists(logo_path): return
    logo = Image.open(logo_path).convert("RGBA")
    max_w = int(canvas.width * scale)
    r = max_w / logo.width
    logo = logo.resize((max(1,int(logo.width*r)), max(1,int(logo.height*r))), Image.LANCZOS)
    x,y = margin, margin
    if "right" in corner: x = canvas.width - logo.width - margin
    if "bottom" in corner: y = canvas.height - logo.height - margin
    canvas.alpha_composite(logo, (x,y))

def price_badge(canvas: Image.Image, text: str, font: ImageFont.ImageFont, center: Tuple[int,int], bg=(20,184,166,235), fg=(255,255,255,255)):
    # pill badge at given center
    draw = ImageDraw.Draw(canvas)
    tw = draw.textlength(text, font=font)
    th = font.getbbox(text)[3]-font.getbbox(text)[1]
    pad_x, pad_y, radius = 28, 16, 28
    bw, bh = int(tw+2*pad_x), int(th+2*pad_y)
    x = int(center[0]-bw/2)
    y = int(center[1]-bh/2)
    # shadow
    sd = Image.new("RGBA", (bw, bh), (0,0,0,0))
    ImageDraw.Draw(sd).rounded_rectangle([0,0,bw,bh], radius=radius, fill=(0,0,0,120))
    sd = sd.filter(ImageFilter.GaussianBlur(10))
    canvas.alpha_composite(sd, (x+2, y+3))
    # body
    rr = Image.new("RGBA", (bw, bh), (0,0,0,0))
    ImageDraw.Draw(rr).rounded_rectangle([0,0,bw,bh], radius=radius, fill=bg)
    canvas.alpha_composite(rr, (x,y))
    # text
    draw = ImageDraw.Draw(canvas)
    draw.text((x+pad_x, y+pad_y-2), text, font=font, fill=fg)

def build_poster(
    product_path: str,
    size: Tuple[int,int],
    colors: List[Tuple[int,int,int]],
    title: str, subtitle: str, price: Optional[str], cta: Optional[str],
    logo: Optional[str], logo_pos: str, logo_scale: float, logo_margin: int,
    rtl: bool, font_title: Optional[str], font_sub: Optional[str], font_ui: Optional[str],
    reflection: bool, safe_pad: int
) -> Image.Image:
    W,H = size
    bg = gradient((W,H), colors, vertical=True).convert("RGBA")
    canvas = bg.copy()

    # Load product
    prod = Image.open(product_path)
    if prod.mode != "RGBA": prod = prod.convert("RGBA")

    # Optional reflection
    if reflection:
        prod = add_reflection(prod, alpha=90)

    # Scale product
    max_w = int(W * 0.70)
    max_h = int(H * (0.60 if reflection else 0.55))
    ratio = min(max_w/prod.width, max_h/prod.height)
    prod_resized = prod.resize((max(1,int(prod.width*ratio)), max(1,int(prod.height*ratio))), Image.LANCZOS)

    # Shadow from alpha
    shadow = soft_shadow_from_alpha(prod_resized, blur=35, spread=4, y_offset=24, opacity=180)

    # Composite product centered
    px = W//2 - prod_resized.width//2
    py = int(H*0.28) - prod_resized.height//2
    # ensure within safe area
    py = max(safe_pad, min(py, H - prod_resized.height - safe_pad))
    # paste shadow then product
    tmp = Image.new("RGBA", (W,H), (0,0,0,0))
    tmp.alpha_composite(shadow, (px, py))
    tmp.alpha_composite(prod_resized, (px, py))
    canvas = Image.alpha_composite(canvas, tmp)

    # Texts
    title_font = load_font(font_title, size=int(W*0.075))
    sub_font = load_font(font_sub or font_title, size=int(W*0.035))
    ui_font = load_font(font_ui or font_title, size=int(W*0.040))
    white = (255,255,255)
    gray = (229,231,235)

    draw_text_center(canvas, title, title_font, white, int(H*0.12), W - 2*safe_pad, rtl=rtl)
    draw_text_center(canvas, subtitle, sub_font, gray, int(H*0.20), W - 2*safe_pad, rtl=rtl)

    # Price badge (centered under product)
    if price:
        price_badge(canvas, shape_rtl(price) if rtl else price, ui_font, (W//2, int(py + prod_resized.height + W*0.06)))

    # CTA button (optional)
    if cta:
        tw = ImageDraw.Draw(canvas).textlength(shape_rtl(cta) if rtl else cta, font=ui_font)
        btn_w = int(tw + W*0.12)
        btn_h = int(ui_font.size*2.0)
        bx = W//2 - btn_w//2
        by = int(H*0.86 - btn_h//2)
        # shadow
        sd = Image.new("RGBA", (btn_w, btn_h), (0,0,0,0))
        ImageDraw.Draw(sd).rounded_rectangle([0,0,btn_w,btn_h], radius=btn_h//2, fill=(0,0,0,110))
        sd = sd.filter(ImageFilter.GaussianBlur(8))
        canvas.alpha_composite(sd, (bx+2, by+3))
        # body
        body = Image.new("RGBA", (btn_w, btn_h), (0,0,0,0))
        ImageDraw.Draw(body).rounded_rectangle([0,0,btn_w,btn_h], radius=btn_h//2, fill=(37,99,235,230))
        canvas.alpha_composite(body, (bx,by))
        # text
        d = ImageDraw.Draw(canvas)
        d.text((bx + (btn_w-tw)//2, by + (btn_h-ui_font.size)//2 - 2), shape_rtl(cta) if rtl else cta, font=ui_font, fill=(255,255,255))

    # Logo
    place_logo(canvas, logo, logo_pos, logo_scale, logo_margin)

    return canvas.convert("RGB")

def main():
    ap = argparse.ArgumentParser(description="Generate product posters for IG (square/4:5/9:16) with shadow, reflection, badge, logo.")
    ap.add_argument("--product", required=True, help="Product image (PNG with transparency preferred)")
    ap.add_argument("--title", default="Premium Product")
    ap.add_argument("--subtitle", default="Handcrafted • Durable • Everyday Comfort")
    ap.add_argument("--price", default=None)
    ap.add_argument("--cta", default=None)

    ap.add_argument("--colors", default="#0f172a,#1f2937", help="Gradient colors like '#111827,#0ea5e9'")
    ap.add_argument("--vertical", action="store_true", help="(kept for future)")

    ap.add_argument("--logo", default=None)
    ap.add_argument("--logo-pos", choices=["top-left","top-right","bottom-left","bottom-right"], default="top-left")
    ap.add_argument("--logo-scale", type=float, default=0.12)
    ap.add_argument("--logo-margin", type=int, default=40)

    ap.add_argument("--rtl", action="store_true", help="Enable RTL shaping if using Persian/Arabic text")
    ap.add_argument("--font-title", default=None)
    ap.add_argument("--font-sub", default=None)
    ap.add_argument("--font-ui", default=None)

    ap.add_argument("--reflection", type=int, default=0, help="1 to enable product reflection")
    ap.add_argument("--safe-pad", type=int, default=64)

    ap.add_argument("--export-square", type=int, default=1)
    ap.add_argument("--export-45", type=int, default=1)
    ap.add_argument("--export-916", type=int, default=0)
    ap.add_argument("--outdir", default="./out")
    ap.add_argument("--basename", default="poster")

    args = ap.parse_args()
    os.makedirs(args.outdir, exist_ok=True)
    colors = [parse_color(c) for c in args.colors.split(",")]

    tasks = []
    if args.export_square: tasks.append(("square",(1080,1080)))
    if args.export_45:     tasks.append(("4x5",(1080,1350)))
    if args.export_916:    tasks.append(("9x16",(1080,1920)))

    for tag, size in tasks:
        img = build_poster(
            product_path=args.product,
            size=size,
            colors=colors,
            title=args.title,
            subtitle=args.subtitle,
            price=args.price,
            cta=args.cta,
            logo=args.logo,
            logo_pos=args.logo_pos,
            logo_scale=args.logo_scale,
            logo_margin=args.logo_margin,
            rtl=args.rtl,
            font_title=args.font_title,
            font_sub=args.font_sub,
            font_ui=args.font_ui,
            reflection=bool(args.reflection),
            safe_pad=args.safe_pad
        )
        out = os.path.join(args.outdir, f"{args.basename}_{tag}.jpg")
        img.save(out, quality=95, subsampling="4:2:0", optimize=True, progressive=True)
        print(f"✅ Saved {out}")

if __name__ == "__main__":
    main()
