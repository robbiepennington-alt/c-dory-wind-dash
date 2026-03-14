import streamlit as st
import requests
import re

# --- Capt's Dashboard Configuration ---
# Your personalized safety limits for the C-Dory 22
LIMITS = {"max_gust": 15, "max_avg": 15, "yellow_zone": 10}

def get_status(avg, gust):
    """Determines the safety color based on your rules."""
    if gust >= LIMITS["max_gust"] or avg >= LIMITS["max_avg"]:
        return "🛑 RED", "Avoid: Conditions exceeding safety limits."
    elif avg >= LIMITS["yellow_zone"]:
        return "⚠️ YELLOW", "Caution: Bumpy conditions expected."
    return "✅ GREEN", "Clear: Conditions within comfort zone."

# --- The App Interface ---
st.set_page_config(page_title="C-Dory Dash", page_icon="⚓")
st.title("🚢 C-Dory Captain's Dashboard")

# A text area to paste or fetch NWS forecasts
forecast_text = st.text_area("NWS Forecast Text", "South wind 10 to 15 kt. Gusts to 24 kt.")

if st.button("🔄 Analyze Forecast"):
    # Extracting numbers using patterns
    wind_match = re.search(r"(\d+) to (\d+) kt", forecast_text)
    gust_match = re.search(r"Gusts to (\d+) kt", forecast_text)
    
    if wind_match:
        low, high = int(wind_match.group(1)), int(wind_match.group(2))
        avg = (low + high) / 2
        gust = int(gust_match.group(1)) if gust_match else high
        
        status, msg = get_status(avg, gust)
        
        # Displaying the "Big Result"
        st.header(f"Status: {status}")
        st.info(f"Calculated Average: {avg} kt | Max Gusts: {gust} kt")
        st.write(msg)
    else:
        st.error("Could not find wind speeds. Please check the NWS text format.")