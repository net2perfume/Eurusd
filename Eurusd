import streamlit as st
import yfinance as yf
import pandas as pd
import numpy as np
import time

st.set_page_config(page_title="Signal Bot Pro v2", page_icon="📈", layout="centered")
st.markdown("<h1 style='text-align:center;'>📈 Signal Bot Pro v2</h1>", unsafe_allow_html=True)
st.markdown("<p style='text-align:center; color:grey;'>Pair Change + OTC Mode</p>", unsafe_allow_html=True)

mode = st.radio("Mode Chunno:", ["Real Market (Auto)", "OTC (Manual Price)"], horizontal=True)

pairs = {
    "EUR/USD": "EURUSD=X",
    "GBP/USD": "GBPUSD=X",
    "USD/JPY": "USDJPY=X",
    "AUD/USD": "AUDUSD=X",
    "USD/CAD": "USDCAD=X",
    "EUR/GBP": "EURGBP=X",
    "Gold (XAU/USD)": "GC=F",
    "BTC/USD": "BTC-USD"
}

if mode == "Real Market (Auto)":
    pair_name = st.selectbox("Pair Chunno:", list(pairs.keys()))
    ticker = pairs[pair_name]
    df = yf.download(ticker, interval="5m", period="1d", progress=False)
    df.columns = [c[0] if isinstance(c, tuple) else c for c in df.columns]
    close = df['Close'].values.flatten().astype(float)
    delta = np.diff(close)
    gain = np.where(delta > 0, delta, 0)
    loss = np.where(delta < 0, -delta, 0)
    avg_gain = pd.Series(gain).rolling(14).mean().iloc[-1]
    avg_loss = pd.Series(loss).rolling(14).mean().iloc[-1]
    rs = avg_gain / avg_loss if avg_loss != 0 else 100
    rsi = float(100 - (100 / (1 + rs)))
    ema20 = float(pd.Series(close).ewm(span=20).mean().iloc[-1])
    price = float(close[-1])
    high_50 = float(df['High'].tail(50).max())
    low_50 = float(df['Low'].tail(50).min())
else:
    st.info("OTC ka data broker ke paas hota hai, isliye price haath se daalo")
    pair_name = st.selectbox("OTC Pair Chunno:", ["EUR/USD OTC", "GBP/USD OTC", "USD/JPY OTC", "AUD/USD OTC"])
    price = st.number_input("Quotex me abhi Price kya hai?", value=1.08300, format="%.5f")
    high_50 = st.number_input("Upar wali Deewar (Resistance) kya hai?", value=1.08400, format="%.5f")
    low_50 = st.number_input("Neeche wali Deewar (Support) kya hai?", value=1.08200, format="%.5f")
    rsi = st.slider("RSI kya hai? (Quotex me dekho)", 0, 100, 50)
    ema20 = st.number_input("EMA 20 kya hai?", value=price, format="%.5f")

near_r = abs(price - high_50) < 0.0005
near_s = abs(price - low_50) < 0.0005

if near_r and rsi > 65 and price < ema20:
    st.error("### ▼ SELL - DOWN")
    st.write("Resistance + RSI High + EMA ke neeche")
elif near_s and rsi < 35 and price > ema20:
    st.success("### ▲ BUY - UP")
    st.write("Support + RSI Low + EMA ke upar")
else:
    st.warning("### • NO TRADE - WAIT")
    st.write("Price beech me hai")

c1, c2, c3 = st.columns(3)
c1.metric("PRICE", f"{price:.5f}")
c2.metric("RSI", f"{rsi:.1f}")
c3.metric("EMA 20", f"{ema20:.5f}")
c4, c5 = st.columns(2)
c4.metric("RESISTANCE", f"{high_50:.5f}")
c5.metric("SUPPORT", f"{low_50:.5f}")
st.caption(f"Pair: {pair_name} • Mode: {mode} • Martingale OFF • 1% Risk")
if mode == "Real Market (Auto)":
    time.sleep(30)
    st.rerun()
