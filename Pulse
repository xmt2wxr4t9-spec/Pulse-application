import streamlit as st
import datetime

# --- OPTIMIZED UI ENGINE ---
st.set_page_config(page_title="Pulse 2.0", page_icon="⚡", layout="centered")

# CSS: Added 'will-change: transform' for smoother mobile scrolling
st.markdown("""
    <style>
    .stApp { background: linear-gradient(180deg, #F0F4F8 0%, #D9E2EC 100%); }
    .section-card {
        background: rgba(255, 255, 255, 0.6);
        padding: 24px;
        border-radius: 28px;
        backdrop-filter: blur(12px);
        border: 1px solid rgba(255, 255, 255, 0.3);
        margin-bottom: 20px;
        will-change: transform; 
    }
    .value { color: #102A43; font-size: 26px; font-weight: 800; }
    </style>
    """, unsafe_allow_html=True)

# --- BUG FIX: PERSISTENT STATE ---
# Initializing keys explicitly to prevent data loss on reruns
for key, val in {'balance': 1240.0, 'steps': 4150, 'energy': 72, 'journal_text': ""}.items():
    if key not in st.session_state:
        st.session_state[key] = val

# --- DYNAMIC LOGIC ENGINE ---
now = datetime.datetime.now()
# Efficiency: Calculate forecast based on hours remaining in day
hours_left = 24 - now.hour
dynamic_forecast = st.session_state.balance - (hours_left * 2.5) # Assuming $2.50/hr spend

# --- RENDER SECTIONS ---
st.title("⚡ Pulse")

# 1. PREDICTIVE BANNER
with st.container():
    if st.session_state.energy > 60:
        st.info(f"✨ **Forecast:** End day with ${dynamic_forecast:.2f} and {st.session_state.steps + 2000} steps.")
    else:
        st.warning("⚠️ **Agent:** Energy is low. High-focus tasks deferred.")

# 2. FINANCE & VITALITY (Unified Card)
with st.container():
    st.markdown("<div class='section-card'>", unsafe_allow_html=True)
    c1, c2 = st.columns(2)
    c1.metric("Wallet", f"${st.session_state.balance:.2f}")
    c2.metric("Steps", st.session_state.steps, delta="1.2k more than yesterday")
    
    if st.button("Log 10-Min Walk (+1000 steps)"):
        st.session_state.steps += 1000
        st.session_state.energy = min(100, st.session_state.energy + 5)
        st.rerun()
    st.markdown("</div>", unsafe_allow_html=True)

# 3. SOCIAL & JOURNAL (Bug-Proofed)
with st.container():
    st.markdown("<div class='section-card'>", unsafe_allow_html=True)
    # Using 'key' binds the input directly to session_state so it survives reruns
    st.text_input("One win from today?", key="journal_text", placeholder="Type here...")
    if st.button("Capture Pulse"):
        st.toast(f"Saved: {st.session_state.journal_text}")
    st.markdown("</div>", unsafe_allow_html=True)

# 4. TIMELINE
with st.container():
    st.markdown("<div class='section-card'>", unsafe_allow_html=True)
    st.markdown(f"**{now.hour}:00 • Current Window**")
    st.caption("💡 Move now to keep metabolism high before dinner.")
    st.markdown("</div>", unsafe_allow_html=True)
