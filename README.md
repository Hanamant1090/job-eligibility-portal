import importlib.util
import os
import subprocess
import sys
import urllib.request
from datetime import datetime


def setup_environment():
    try:
        import pip  # noqa: F401
    except ImportError:
        get_pip_path = os.path.join(os.getcwd(), "get-pip.py")
        url = "https://bootstrap.pypa.io/get-pip.py"
        urllib.request.urlretrieve(url, get_pip_path)
        subprocess.run([sys.executable, get_pip_path], check=True)
        if os.path.exists(get_pip_path):
            os.remove(get_pip_path)

    required = {
        "streamlit": "streamlit",
        "cv2": "opencv-python",
        "pandas": "pandas",
        "numpy": "numpy",
        "qrcode": "qrcode",
        "PIL": "pillow",
    }

    for module, package in required.items():
        if importlib.util.find_spec(module) is None:
            subprocess.run([sys.executable, "-m", "pip", "install", package], check=True)


setup_environment()

import cv2
import numpy as np
import pandas as pd
import qrcode
import streamlit as st

HAS_TORCH = False
try:
    import torch

    HAS_TORCH = True
except ImportError:
    HAS_TORCH = False

if __name__ == "__main__" and not st.runtime.exists():
    subprocess.run([sys.executable, "-m", "streamlit", "run", __file__], check=False)
    sys.exit()

st.set_page_config(page_title="Presidency University Attendance Analytics", layout="wide", page_icon="🎓")

st.markdown(
    """
    <style>
    .stApp {
        background-color: #0f172a !important;
        color: #f8fafc !important;
    }
    .univ-card {
        border: 2px solid #3b82f6;
        border-radius: 14px;
        padding: 24px;
        background-color: #1e293b;
        box-shadow: 0 10px 25px -5px rgba(0, 0, 0, 0.5);
        margin-bottom: 25px;
        text-align: center;
    }
    .univ-header-link {
        text-decoration: none !important;
        display: inline-block;
    }
    .univ-header {
        color: #60a5fa;
        font-size: 32px;
        font-weight: 800;
        letter-spacing: 1px;
        margin-bottom: 4px;
        transition: color 0.3s ease, transform 0.2s ease;
    }
    .univ-header-link:hover .univ-header {
        color: #93c5fd;
        transform: scale(1.02);
    }
    .univ-address {
        text-align: center;
        color: #94a3b8;
        font-size: 14px;
        font-weight: 500;
        margin-bottom: 5px;
    }
    .stTextInput label, .stSelectbox label, .stSlider label {
        color: #f8fafc !important;
        font-weight: 700 !important;
        font-size: 15px !important;
    }
    .stTextInput input, .stSelectbox div[data-baseweb="select"] {
        background-color: #0f172a !important;
        color: #ffffff !important;
        border: 2px solid #334155 !important;
        border-radius: 8px !important;
        font-size: 15px !important;
        font-weight: 500 !important;
    }
    @keyframes popIn {
        0% { transform: scale(0.6); opacity: 0; }
        70% { transform: scale(1.1); opacity: 1; }
        100% { transform: scale(1.0); opacity: 1; }
    }
    .status-present-badge {
        animation: popIn 0.5s ease-out forwards;
        background: linear-gradient(135deg, #059669 0%, #10b981 100%);
        color: white;
        font-weight: 900;
        font-size: 28px;
        letter-spacing: 2px;
        text-align: center;
        padding: 16px 20px;
        border-radius: 10px;
        box-shadow: 0 6px 20px rgba(16, 185, 129, 0.4);
        margin: 20px 0;
    }
    .section-border {
        border-left: 5px solid #3b82f6;
        padding-left: 14px;
        margin-top: 20px;
        margin-bottom: 18px;
    }
    .section-border h3 {
        color: #f8fafc !important;
        font-weight: 800 !important;
        font-size: 20px !important;
        margin: 0 !important;
    }
    .stTabs [data-baseweb="tab"] {
        color: #94a3b8 !important;
        font-weight: 600 !important;
    }
    .stTabs [aria-selected="true"] {
        color: #60a5fa !important;
    }
    </style>
""",
    unsafe_allow_html=True,
)

st.markdown(
    """
    <div class="univ-card">
        <a href="https://presidencyuniversity.in/" target="_blank" class="univ-header-link">
            <div class="univ-header">🎓 PRESIDENCY UNIVERSITY</div>
        </a>
        <div class="univ-address">Rajanukunte, Yelahanka, Bengaluru, Karnataka</div>
    </div>
""",
    unsafe_allow_html=True,
)

if HAS_TORCH and torch.cuda.is_available():
    gpu_name = torch.cuda.get_device_name(0)
    st.sidebar.success(f"⚡ GPU Accelerated: {gpu_name}")
else:
    st.sidebar.info("💻 Mode: CPU Processing (Laptop Environment)")

os.makedirs("QRCodes", exist_ok=True)
attendance_file = "attendance.csv"
columns = ["Name", "USN", "Subject", "Date", "Time"]

if os.path.exists(attendance_file):
    attendance = pd.read_csv(attendance_file, dtype=str).fillna("")
    if "Subject" not in attendance.columns:
        attendance["Subject"] = "General Class"
    attendance = attendance[columns]
else:
    attendance = pd.DataFrame(columns=columns)

if "form_key" not in st.session_state:
    st.session_state.form_key = 0


def build_analytics_df(df: pd.DataFrame) -> pd.DataFrame:
    analytics = df.copy()
    analytics["Name"] = analytics["Name"].astype(str).str.strip()
    analytics["USN"] = analytics["USN"].astype(str).str.strip()
    analytics["Subject"] = analytics["Subject"].astype(str).str.strip()
    analytics["Date_dt"] = pd.to_datetime(analytics["Date"], errors="coerce")
    analytics["Time_dt"] = pd.to_datetime(analytics["Time"], format="%H:%M:%S", errors="coerce")
    analytics["Hour"] = analytics["Time_dt"].dt.hour
    analytics["Day_of_Week"] = analytics["Date_dt"].dt.day_name()
    return analytics


tab1, tab2, tab3 = st.tabs(["📝 Record Attendance", "📋 Attendance Log & Management", "📈 Attendance Analytics"])

with tab1:
    st.markdown('<div class="section-border"><h3>1. Select Subject & Enter Student Details</h3></div>', unsafe_allow_html=True)

    subject_list = [
        "Java Programming Lab",
        "Database Management Systems",
        "Data Structures & Algorithms",
        "Operating Systems",
        "Web Technologies",
        "General Class",
    ]
    selected_subject = st.selectbox("Course / Subject Name", subject_list, key=f"subj_{st.session_state.form_key}")

    col1, col2 = st.columns(2)
    with col1:
        input_name = st.text_input("Student Name", key=f"name_{st.session_state.form_key}", placeholder="e.g. Rahul Sharma")
    with col2:
        input_usn = st.text_input("USN / Registration No.", key=f"usn_{st.session_state.form_key}", placeholder="e.g. 1PU21CS001")

    if input_name and input_usn:
        clean_name = str(input_name).strip()
        clean_usn = str(input_usn).strip()
        qr_data = f"{clean_name},{clean_usn}"
        qr_img = qrcode.make(qr_data)
        qr_path = os.path.join("QRCodes", f"{clean_usn}.png")
        qr_img.save(qr_path)

        st.success(f"QR Code generated for **{clean_name}** ({clean_usn})")
        st.markdown('<div class="section-border"><h3>2. Scan QR Code</h3></div>', unsafe_allow_html=True)
        st.info("Point the QR Code to your webcam and click **'Take Photo'**.")

        camera_photo = st.camera_input("Camera Scanner", key=f"cam_{st.session_state.form_key}")

        if camera_photo is not None:
            bytes_data = camera_photo.getvalue()
            cv_img = cv2.imdecode(np.frombuffer(bytes_data, np.uint8), cv2.IMREAD_COLOR)

            detector = cv2.QRCodeDetector()
            data, _, _ = detector.detectAndDecode(cv_img)

            if data and data.strip():
                if "," in data:
                    sname, susn = data.split(",", 1)
                else:
                    sname = clean_name
                    susn = clean_usn if clean_usn else data.strip()

                sname = str(sname).strip()
                susn = str(susn).strip()
                today = datetime.now().strftime("%Y-%m-%d")
                current_time = datetime.now().strftime("%H:%M:%S")

                exists = (
                    (attendance["USN"] == susn)
                    & (attendance["Date"] == today)
                    & (attendance["Subject"] == selected_subject)
                ).any()

                if not exists:
                    new_entry = pd.DataFrame(
                        [{"Name": sname, "USN": susn, "Subject": selected_subject, "Date": today, "Time": current_time}]
                    )
                    attendance = pd.concat([attendance, new_entry], ignore_index=True)
                    attendance.to_csv(attendance_file, index=False)

                    st.markdown('<div class="status-present-badge">✓ MARKED PRESENT</div>', unsafe_allow_html=True)
                    st.success(f"Attendance recorded for **{sname}** ({susn}) in **{selected_subject}** at {current_time}.")
                else:
                    st.warning(f"ℹ️ Attendance for **{sname}** ({susn}) was already recorded today for **{selected_subject}**.")

                st.divider()
                st.write("#### ❓ Process Next Student?")
                col_yes, col_no = st.columns(2)

                with col_yes:
                    if st.button("➡️ Yes, Process Next", type="primary"):
                        st.session_state.form_key += 1
                        st.rerun()

                with col_no:
                    if st.button("🛑 Finish"):
                        st.info("Session paused.")
            else:
                st.error("❌ No QR Code detected. Adjust lighting and align the QR clearly.")

with tab2:
    st.markdown('<div class="section-border"><h3>Daily Records & Controls</h3></div>', unsafe_allow_html=True)

    if not attendance.empty:
        col_metric1, col_metric2 = st.columns(2)
        col_metric1.metric("Total Entries Today", int((attendance["Date"] == datetime.now().strftime("%Y-%m-%d")).sum()))
        col_metric2.metric("Total Historical Records", int(len(attendance)))

        st.markdown("🔗 **To check detailed academic records, visit the [Linways Student Portal](https://presidencyuniversity.linways.com/student/).**")
        st.divider()

        col_search, col_dl = st.columns([3, 2])
        with col_search:
            search_query = st.text_input("🔍 Search Student Name or USN", "", placeholder="Type name or USN...").strip().lower()

        with col_dl:
            st.write("")
            st.write("")
            st.download_button(
                label="📥 Download CSV Report",
                data=attendance.to_csv(index=False),
                file_name=f"Attendance_{datetime.now().strftime('%Y_%m_%d')}.csv",
                mime="text/csv",
                use_container_width=True,
            )

        if search_query:
            filtered_df = attendance[
                attendance["Name"].str.lower().str.contains(search_query, na=False)
                | attendance["USN"].str.lower().str.contains(search_query, na=False)
            ]
            st.dataframe(filtered_df, use_container_width=True)
        else:
            st.dataframe(attendance, use_container_width=True)

        st.markdown('<div class="section-border"><h3>Delete Record</h3></div>', unsafe_allow_html=True)
        col_del1, col_del2 = st.columns([2, 1])

        with col_del1:
            unique_usns = list(attendance["USN"].unique())
            usn_to_delete = st.selectbox("Select USN to Delete", unique_usns)

            if st.button("Delete Selected Student"):
                attendance = attendance[attendance["USN"] != str(usn_to_delete)]
                attendance.to_csv(attendance_file, index=False)
                st.session_state.form_key += 1
                st.success(f"Deleted USN: **{usn_to_delete}**")
                st.rerun()

        with col_del2:
            st.write("")
            st.write("")
            if st.button("🚨 Clear All Records"):
                empty_df = pd.DataFrame(columns=columns)
                empty_df.to_csv(attendance_file, index=False)
                st.session_state.form_key += 1
                st.warning("All records cleared!")
                st.rerun()
    else:
        st.info("No attendance records logged yet.")

with tab3:
    st.markdown('<div class="section-border"><h3>Attendance KPIs, Trends & Risk Analysis</h3></div>', unsafe_allow_html=True)

    if not attendance.empty:
        adf = build_analytics_df(attendance)

        subject_options = ["All Subjects"] + sorted(adf["Subject"].dropna().unique().tolist())
        chosen_subject = st.selectbox("Filter Analytics by Subject", subject_options)
        threshold_pct = st.slider("Minimum Attendance Rate Threshold (%)", min_value=50, max_value=95, value=75, step=5)

        sub_df = adf if chosen_subject == "All Subjects" else adf[adf["Subject"] == chosen_subject]

        total_sessions = sub_df.groupby("Subject")["Date"].nunique().sum() if chosen_subject == "All Subjects" else sub_df["Date"].nunique()
        unique_students = sub_df["USN"].nunique()
        total_checkins = len(sub_df)
        avg_rate = (total_checkins / (unique_students * total_sessions) * 100.0) if (unique_students and total_sessions) else 0.0

        k1, k2, k3, k4 = st.columns(4)
        k1.metric("Unique Students", int(unique_students))
        k2.metric("Recorded Sessions", int(total_sessions))
        k3.metric("Total Check-ins", int(total_checkins))
        k4.metric("Overall Attendance Rate", f"{avg_rate:.1f}%")

        st.divider()

        c_left, c_right = st.columns(2)

        with c_left:
            st.subheader("Check-ins by Subject")
            subj_counts = adf.groupby("Subject")["USN"].count().sort_values(ascending=False)
            st.bar_chart(subj_counts)

        with c_right:
            st.subheader("Check-ins by Hour of Day")
            hour_counts = sub_df["Hour"].dropna().astype(int).value_counts().sort_index()
            hour_counts.index = [f"{h:02d}:00" for h in hour_counts.index]
            st.bar_chart(hour_counts)

        st.subheader("Daily Attendance Trend")
        daily_counts = sub_df.groupby("Date")["USN"].count().sort_index()
        st.line_chart(daily_counts)

        st.subheader("Student Attendance Summary & Low-Attendance Watchlist")
        student_summary = (
            sub_df.groupby(["USN", "Name"])
            .agg(
                classes_attended=("Date", "nunique"),
                total_logs=("Date", "count"),
                first_checkin=("Time", "min"),
                last_checkin=("Time", "max"),
            )
            .reset_index()
        )
        denom = max(int(total_sessions), 1)
        student_summary["attendance_pct"] = ((student_summary["classes_attended"] / denom) * 100.0).round(1)
        student_summary["status"] = np.where(
            student_summary["attendance_pct"] < threshold_pct,
            f"Below {threshold_pct}%",
            "On Track",
        )
        student_summary = student_summary.sort_values(by="attendance_pct", ascending=True)

        st.dataframe(student_summary, use_container_width=True)
    else:
        st.info("Record attendance in Tab 1 first to generate analytics charts and student summaries.")
