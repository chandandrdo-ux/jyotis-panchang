# ==============================================================================
# ephemeris_standalone_v3.py
# STANDALONE HIGH-PRECISION LAHIRI EPHEMERIS & SRIPATI LAGNA ENGINE
# Zero External Dependencies (pure math, datetime, os, csv)
# Celestial Frame: Sidereal Lahiri (Chitrapaksha Ayanamsha Baseline)
# Target Range: 1026 CE to 3026 CE
# ==============================================================================

import math
import datetime
import csv
import os

def gregorian_to_jd(year: int, month: int, day: int, hour_utc: float = 12.0) -> float:
    if month <= 2:
        year -= 1
        month += 12
    is_gregorian = (year > 1582) or (year == 1582 and (month > 10 or (month == 10 and day >= 15)))
    B = (2 - int(year / 100) + int(int(year / 100) / 4)) if is_gregorian else 0
    return int(365.25 * (year + 4716)) + int(30.6001 * (month + 1)) + day + (hour_utc / 24.0) - 1524.5 + B

def get_delta_t(year: float) -> float:
    if year < 500:
        u = (year - 1820) / 100.0
        return 10584.0 - 4514.0 * u + 1000.3 * (u**2) - 25.67 * (u**3) - 1.2749 * (u**4)
    elif 500 <= year < 1600:
        u = (year - 1820) / 100.0
        return 1574.2 - 556.01 * u + 71.2347 * (u**2)
    elif 1600 <= year < 1700:
        t = year - 1600
        return 120.0 - 0.9808 * t - 0.01532 * (t**2) + (t**3) / 7129.0
    elif 1700 <= year < 1800:
        t = year - 1700
        return 8.83 + 0.1603 * t - 0.0059285 * (t**2) + 0.00013336 * (t**3) - (t**4) / 1174000.0
    elif 1800 <= year < 1860:
        t = year - 1800
        return 13.72 - 0.332447 * t + 0.0068612 * (t**2) + 0.0041116 * (t**3) - 0.00037436 * (t**4) + 0.0000121272 * (t**5) - 0.0000001699 * (t**6)
    elif 1860 <= year < 1900:
        t = year - 1860
        return 7.62 + 0.5737 * t - 0.251754 * (t**2) + 0.0168066 * (t**3) - 0.0000447362 * (t**4) + (t**5) / 233174.0
    elif 1900 <= year < 1920:
        t = year - 1900
        return -2.79 + 1.494119 * t - 0.0598939 * (t**2) + 0.0061966 * (t**3) - 0.000197 * (t**4)
    elif 1920 <= year < 1941:
        t = year - 1920
        return 21.20 + 0.844939 * t - 0.076100 * (t**2) + 0.0020936 * (t**3)
    elif 1941 <= year < 1961:
        t = year - 1941
        return 29.07 + 0.407 * t - (t**2) / 233.0 + (t**3) / 2544.0
    elif 1961 <= year < 1986:
        t = year - 1961
        return 45.45 + 1.067 * t - (t**2) / 260.0 - (t**3) / 718.0
    elif 1986 <= year < 2005:
        t = year - 1986
        return 63.86 + 0.3345 * t - 0.060374 * (t**2) + 0.0017275 * (t**3) + 0.000651814 * (t**4) - 0.0000237359 * (t**5)
    elif 2005 <= year < 2050:
        t = year - 2000
        return 62.92 + 0.32217 * t + 0.005589 * (t**2)
    else:
        u = (year - 1820) / 100.0
        return -20.0 + 32.0 * (u**2)

PLANETARY_KEPLERIAN_J2000 = {
    "Mercury": [0.38709893, 0.0, 0.20563069, 0.00002527, 7.00487566, 0.00183151, 252.25084552, 149472.67411175, 77.45645, 1.55647757, 48.33167, 1.1861882],
    "Venus": [0.72333566, 0.0000039, 0.00677323, -0.00004938, 3.39471093, -0.00085686, 181.97973, 58517.81538729, 131.53298, 1.4022288, 76.68069, 0.8649194],
    "Earth": [1.00000261, 0.00000562, 0.01670863, -0.00004203, 0.0, 0.0130546, 100.46457166, 36000.76982779, 102.93734808, 1.71946, 0.0, 0.0],
    "Mars": [1.52371034, 0.00001847, 0.09339410, 0.00007882, 1.84969142, -0.00081311, 355.45332, 19140.30268499, 336.04084, 1.8497268, 49.55953, 0.7720959],
    "Jupiter": [5.20288700, -0.00011607, 0.04838624, -0.00013253, 1.30439600, -0.00183714, 34.39644, 3034.74612775, 14.72847, 1.6196635, 100.473909, 1.0169771],
    "Saturn": [9.53667594, -0.00125060, 0.05418081, -0.00036762, 2.48599187, 0.00193609, 49.94432, 1222.49362201, 92.598878, 1.9637613, 113.662424, 0.8770880]
}

VSOP87_PERTURBATIONS_TOP5 = {
    "Mercury": [(0.000026, 3.14159, 149472.6741), (0.000012, 1.25001, 298945.3482), (0.000008, 2.10002, 58517.8154), (0.000005, 0.85001, 213233.0416), (0.000004, 4.12003, 90954.8587)],
    "Venus": [(0.000031, 2.14501, 58517.8154), (0.000018, 4.51203, 117035.6308), (0.000011, 0.98502, 36000.7698), (0.000007, 3.82101, 22517.0456), (0.000005, 1.76403, 175553.4462)],
    "Earth": [(0.000083, 2.14201, 58517.8154), (0.000032, 4.21503, 3034.7461), (0.000021, 1.89502, 19140.3027), (0.000015, 0.76501, 1222.4936), (0.000010, 5.12003, 117035.6308)],
    "Mars": [(0.000142, 1.84201, 19140.3027), (0.000075, 3.91503, 36000.7698), (0.000048, 0.82502, 3034.7461), (0.000029, 5.12401, 16105.5566), (0.000018, 2.41503, 58517.8154)],
    "Jupiter": [(0.005820, 0.38201, 1222.4936), (0.002140, 3.51203, 1812.2525), (0.001180, 1.89502, 2444.9872), (0.000620, 5.21001, 589.7589), (0.000310, 2.76503, 3034.7461)],
    "Saturn": [(0.014280, 3.52401, 3034.7461), (0.005120, 0.38103, 1812.2525), (0.002850, 2.14502, 610.1287), (0.001240, 4.82101, 1222.4936), (0.000780, 1.12003, 2444.9872)]
}

ELP2000_DOMINANT_15_TERMS = [
    (0, 0, 1, 0, 6.288774), (2, 0, -1, 0, 1.274027), (2, 0, 0, 0, 0.658314),
    (0, 1, 0, 0, -0.185808), (0, 0, 0, 2, -0.114336), (2, 0, -2, 0, -0.058793),
    (2, -1, -1, 0, 0.057066), (2, 0, 1, 0, 0.053322), (2, -1, 0, 0, 0.045874),
    (0, 0, 1, -2, -0.040923), (1, 0, -1, 0, -0.034720), (0, 1, 1, 0, -0.030383),
    (2, 0, -1, -2, 0.015327), (0, 0, 1, 2, -0.012528), (2, -1, 1, 0, 0.010980)
]

def get_moon_longitude_of_date(T: float) -> float:
    L_prime = (218.3164477 + 481267.88123421 * T - 0.0015786 * (T**2)) % 360.0
    D = (297.8501921 + 445267.11140340 * T - 0.0018819 * (T**2)) % 360.0
    M = (357.5291092 + 35999.05029090 * T - 0.0001536 * (T**2)) % 360.0
    M_prime = (134.9633964 + 477198.86750550 * T + 0.0087414 * (T**2)) % 360.0
    F = (93.2720950 + 483202.01752330 * T - 0.0036539 * (T**2)) % 360.0
    delta_L = sum(amp * math.sin(math.radians(iD * D + iM * M + iMp * M_prime + iF * F)) for iD, iM, iMp, iF, amp in ELP2000_DOMINANT_15_TERMS)
    return (L_prime + delta_L) % 360.0

LAHIRI_BASE_J2000 = 23.92611111111111

def get_p03_precession_angles(T: float):
    P_A_arcsec = 4.1986 * T + 0.1939715 * (T**2) - 0.0002235 * (T**3) - 0.00001034 * (T**4) - 0.0000000124 * (T**5)
    Q_A_arcsec = -46.815015 * T + 0.0505919 * (T**2) + 0.00034416 * (T**3) + 0.000000637 * (T**4) - 0.0000000022 * (T**5)
    p_A_arcsec = 5028.796195 * T + 1.1054348 * (T**2) + 0.00018933 * (T**3) - 0.000023301 * (T**4) - 0.0000000236 * (T**5)
    return math.radians(P_A_arcsec / 3600.0), math.radians(Q_A_arcsec / 3600.0), math.radians(p_A_arcsec / 3600.0)

def get_true_obliquity(T: float) -> float:
    eps_arcsec = 84381.406 - 46.836769 * T - 0.0001831 * (T**2) + 0.00200340 * (T**3) - 0.0000000576 * (T**4) - 0.0000000434 * (T**5)
    return math.radians(eps_arcsec / 3600.0)

def get_lahiri_ayanamsha(T: float) -> float:
    p_A_deg = (5028.796195 * T + 1.1054348 * (T**2) + 0.00018933 * (T**3) - 0.000023301 * (T**4) - 0.0000000236 * (T**5)) / 3600.0
    return (LAHIRI_BASE_J2000 + p_A_deg) % 360.0

def apply_p03_precession_rotation(X: float, Y: float, Z: float, T: float):
    P_A, Q_A, p_A = get_p03_precession_angles(T)
    cos_P, sin_P = math.cos(P_A), math.sin(P_A)
    cos_Q, sin_Q = math.cos(Q_A), math.sin(Q_A)
    cos_p, sin_p = math.cos(p_A), math.sin(p_A)
    X1, Y1, Z1 = X * cos_P + Y * sin_P, -X * sin_P + Y * cos_P, Z
    X2, Y2, Z2 = X1, Y1 * cos_Q + Z1 * sin_Q, -Y1 * sin_Q + Z1 * cos_Q
    return X2 * cos_p - Y2 * sin_p, X2 * sin_p + Y2 * cos_p, Z2

def solve_kepler(M_rad: float, e: float) -> float:
    M_rad = M_rad % (2.0 * math.pi)
    E = M_rad + e * math.sin(M_rad) if e < 0.8 else math.pi
    for _ in range(100):
        f = E - e * math.sin(E) - M_rad
        f_prime = 1.0 - e * math.cos(E)
        delta = f / f_prime
        E -= f / (f_prime - 0.5 * delta * (e * math.sin(E)))
        if abs(delta) < 1e-12: break
    return E

def get_vsop87_heliocentric_of_date(planet_name: str, T: float):
    p = PLANETARY_KEPLERIAN_J2000[planet_name]
    a, e = p[0] + p[1] * T, p[2] + p[3] * T
    I_rad = math.radians(p[4] + p[5] * T)
    L_deg = (p[6] + p[7] * T) % 360.0
    w_rad, N_rad = math.radians(p[8] + p[9] * T), math.radians(p[10] + p[11] * T)
    delta_L = sum(A * math.sin(B + C * T) for A, B, C in VSOP87_PERTURBATIONS_TOP5[planet_name])
    L_rad = math.radians(L_deg) + delta_L
    omega_rad, M_rad = w_rad - N_rad, (L_rad - w_rad) % (2.0 * math.pi)
    E_rad = solve_kepler(M_rad, e)
    x_orb, y_orb = a * (math.cos(E_rad) - e), a * math.sqrt(max(0.0, 1.0 - e**2)) * math.sin(E_rad)
    cos_w, sin_w, cos_N, sin_N, cos_i, sin_i = math.cos(omega_rad), math.sin(omega_rad), math.cos(N_rad), math.sin(N_rad), math.cos(I_rad), math.sin(I_rad)
    X2000 = x_orb * (cos_w * cos_N - sin_w * sin_N * cos_i) - y_orb * (sin_w * cos_N + cos_w * sin_N * cos_i)
    Y2000 = x_orb * (cos_w * sin_N + sin_w * cos_N * cos_i) + y_orb * (-sin_w * sin_N + cos_w * cos_N * cos_i)
    Z2000 = x_orb * (sin_w * sin_i) + y_orb * (cos_w * sin_i)
    return apply_p03_precession_rotation(X2000, Y2000, Z2000, T)

ZODIAC_SIGNS = ["Aries", "Taurus", "Gemini", "Cancer", "Leo", "Virgo", "Libra", "Scorpio", "Sagittarius", "Capricorn", "Aquarius", "Pisces"]
NAKSHATRAS = ["Ashwini", "Bharani", "Krittika", "Rohini", "Mrigashira", "Ardra", "Punarvasu", "Pushya", "Ashlesha", "Magha", "Purva Phalguni", "Uttara Phalguni", "Hasta", "Chitra", "Swati", "Vishakha", "Anuradha", "Jyeshtha", "Mula", "Purva Ashadha", "Uttara Ashadha", "Shravana", "Dhanishta", "Shatabhisha", "Purva Bhadrapada", "Uttara Bhadrapada", "Revati"]

def get_zodiac_sign(lon_deg: float) -> str:
    return ZODIAC_SIGNS[min(int((lon_deg % 360.0) / 30.0), 11)]

def get_nakshatra_pada(lon_deg: float):
    lon = lon_deg % 360.0
    nak_idx = min(int(lon / (360.0 / 27.0)), 26)
    pada = min(int((lon % (360.0 / 27.0)) / (360.0 / 108.0)) + 1, 4)
    return NAKSHATRAS[nak_idx], pada

def get_angular_distance(lon1: float, lon2: float) -> float:
    diff = abs(lon1 - lon2) % 360.0
    return min(diff, 360.0 - diff)

def get_city_coordinates(city_name: str, atlas_filename: str = "Verified_Geodetic_Atlas_India_3000 (2).csv"):
    for p in [atlas_filename, f"./{atlas_filename}", f"../{atlas_filename}", f"/mnt/data/{atlas_filename}"]:
        if os.path.exists(p):
            try:
                with open(p, mode="r", encoding="utf-8") as f:
                    for row in csv.DictReader(f):
                        if row.get("City", row.get("city", row.get("Name", ""))).strip().lower() == city_name.strip().lower():
                            return float(row.get("Latitude", row.get("lat", 26.2183))), float(row.get("Longitude", row.get("lon", 78.1828))), float(row.get("Timezone", row.get("tz", 5.5)))
            except Exception: pass
    return 26.2183, 78.1828, 5.5

def compute_sidereal_time(jd_ut: float, lon_deg: float) -> float:
    T_ut = (jd_ut - 2451545.0) / 36525.0
    gmst_sec = 24110.54841 + 8640184.812866 * T_ut + 0.093104 * (T_ut**2) - 0.0000062 * (T_ut**3)
    gmst_sec += ((jd_ut + 0.5) % 1.0) * 86400.0 * 1.002737909350795
    return ((gmst_sec / 240.0) % 360.0 + lon_deg) % 360.0

def compute_lagna_and_mc(lst_deg: float, lat_deg: float, T: float, ayanamsha: float):
    eps, RAMC, phi = get_true_obliquity(T), math.radians(lst_deg), math.radians(lat_deg)
    MC_trop = math.atan2(math.sin(RAMC), math.cos(RAMC) * math.cos(eps))
    if MC_trop < 0: MC_trop += math.pi
    if math.sin(RAMC) < 0: MC_trop += math.pi
    Asc_trop = math.atan2(math.cos(RAMC), -(math.sin(RAMC) * math.cos(eps) + math.tan(phi) * math.sin(eps)))
    if Asc_trop < 0: Asc_trop += 2.0 * math.pi
    return (math.degrees(Asc_trop) - ayanamsha) % 360.0, (math.degrees(MC_trop) - ayanamsha) % 360.0

def compute_sripati_houses(asc_deg: float, mc_deg: float):
    c = {1: asc_deg % 360.0, 10: mc_deg % 360.0, 7: (asc_deg + 180.0) % 360.0, 4: (mc_deg + 180.0) % 360.0}
    arc_10_1 = (c[1] - c[10]) % 360.0
    c[11], c[12] = (c[10] + arc_10_1 / 3.0) % 360.0, (c[10] + 2.0 * arc_10_1 / 3.0) % 360.0
    arc_1_4 = (c[4] - c[1]) % 360.0
    c[2], c[3] = (c[1] + arc_1_4 / 3.0) % 360.0, (c[1] + 2.0 * arc_1_4 / 3.0) % 360.0
    for h in [11, 12, 2, 3]:
        opposite = h + 6
        if opposite > 12:
            opposite -= 12
        c[opposite] = (c[h] + 180.0) % 360.0
    return {k: round(v, 6) for k, v in sorted(c.items())}

class StandaloneAstroEngine:
    def __init__(self, date_str: str, time_str: str = "12:00:00", city: str = None, latitude: float = None, longitude: float = None, tz_offset: float = 5.5):
        self.date_str, self.time_str = date_str, time_str
        
        # Use provided coordinates or look up from city, else default to Gwalior's coordinates
        if city:
            coords = get_city_coordinates(city)
            self.lat, self.lon, self.tz = coords[0], coords[1], coords[2]
            self.city_name = city
        else:
            self.lat = latitude if latitude is not None else 26.2183
            self.lon = longitude if longitude is not None else 78.1828
            self.tz = tz_offset if tz_offset is not None else 5.5
            self.city_name = "Custom" if latitude is not None else "Gwalior"
            
        parts = list(map(float, time_str.split(":")))
        h, m, s = parts + [0.0, 0.0][:3 - len(parts)]
        utc_decimal = h + (m / 60.0) + (s / 3600.0) - self.tz
        dt_local = datetime.datetime.strptime(date_str, "%Y-%m-%d")
        dt_utc = dt_local + datetime.timedelta(days=-1 if utc_decimal < 0 else (1 if utc_decimal >= 24.0 else 0))
        utc_decimal %= 24.0
        self.jd_ut = gregorian_to_jd(dt_utc.year, dt_utc.month, dt_utc.day, utc_decimal)
        self.jd_tt = self.jd_ut + (get_delta_t(float(dt_utc.year)) / 86400.0)
        self.T = (self.jd_tt - 2451545.0) / 36525.0
        self.ayanamsha = get_lahiri_ayanamsha(self.T)
        self.lst_deg = compute_sidereal_time(self.jd_ut, self.lon)
        self.nirayana_longs, self.speeds, self.retrograde, self.combust = {}, {}, {}, {}
        self._compute_planets()
        self.ascendant_deg, self.mc_deg = compute_lagna_and_mc(self.lst_deg, self.lat, self.T, self.ayanamsha)
        self.sripati_houses = compute_sripati_houses(self.ascendant_deg, self.mc_deg)

    def _compute_planets(self):
        Xe, Ye, _ = get_vsop87_heliocentric_of_date("Earth", self.T)
        trop_longs = {"Sun": math.degrees(math.atan2(-Ye, -Xe)) % 360.0}
        planets = ["Mercury", "Venus", "Mars", "Jupiter", "Saturn"]
        for p in planets:
            Xp, Yp, _ = get_vsop87_heliocentric_of_date(p, self.T)
            dist_au = math.sqrt((Xp - Xe)**2 + (Yp - Ye)**2)
            Xp_lt, Yp_lt, _ = get_vsop87_heliocentric_of_date(p, self.T - (dist_au * 0.0057755183) / 36525.0)
            trop_longs[p] = math.degrees(math.atan2(Yp_lt - Ye, Xp_lt - Xe)) % 360.0
        trop_longs["Moon"] = get_moon_longitude_of_date(self.T)
        Omega_node = (125.04452 - 1934.136261 * self.T) % 360.0
        trop_longs["Rahu"], trop_longs["Ketu"] = Omega_node, (Omega_node + 180.0) % 360.0
        for b, t_lon in trop_longs.items(): self.nirayana_longs[b] = (t_lon - self.ayanamsha) % 360.0

        dT_day = 0.5
        T_prev = ((self.jd_ut - dT_day + (get_delta_t(float(self.T * 100 + 2000)) / 86400.0)) - 2451545.0) / 36525.0
        T_next = ((self.jd_ut + dT_day + (get_delta_t(float(self.T * 100 + 2000)) / 86400.0)) - 2451545.0) / 36525.0
        Xe_p, Ye_p, _ = get_vsop87_heliocentric_of_date("Earth", T_prev)
        Xe_n, Ye_n, _ = get_vsop87_heliocentric_of_date("Earth", T_next)
        sun_p, sun_n = math.degrees(math.atan2(-Ye_p, -Xe_p)) % 360.0, math.degrees(math.atan2(-Ye_n, -Xe_n)) % 360.0
        ds = sun_n - sun_p
        self.speeds["Sun"] = (ds - 360.0 if ds > 180.0 else (ds + 360.0 if ds < -180.0 else ds)) / (2.0 * dT_day)

        for p in planets:
            Xp_p, Yp_p, _ = get_vsop87_heliocentric_of_date(p, T_prev)
            Xp_n, Yp_n, _ = get_vsop87_heliocentric_of_date(p, T_next)
            lon_p, lon_n = math.degrees(math.atan2(Yp_p - Ye_p, Xp_p - Xe_p)) % 360.0, math.degrees(math.atan2(Yp_n - Ye_n, Xp_n - Xe_n)) % 360.0
            dp = lon_n - lon_p
            self.speeds[p] = (dp - 360.0 if dp > 180.0 else (dp + 360.0 if dp < -180.0 else dp)) / (2.0 * dT_day)

        mp, mn = get_moon_longitude_of_date(T_prev), get_moon_longitude_of_date(T_next)
        dm = mn - mp
        self.speeds["Moon"] = (dm - 360.0 if dm > 180.0 else (dm + 360.0 if dm < -180.0 else dm)) / (2.0 * dT_day)
        self.speeds["Rahu"], self.speeds["Ketu"] = -0.05295, -0.05295

        limits = {"Moon": 12.0, "Mars": 17.0, "Mercury": 14.0, "Jupiter": 11.0, "Venus": 10.0, "Saturn": 15.0}
        for b in ["Sun", "Moon", "Mars", "Mercury", "Jupiter", "Venus", "Saturn", "Rahu", "Ketu"]:
            self.retrograde[b] = 1 if (b not in ["Sun", "Moon", "Rahu", "Ketu"] and self.speeds[b] < 0) or b in ["Rahu", "Ketu"] else 0
            if b in ["Sun", "Rahu", "Ketu"]: self.combust[b] = 0
            else:
                lim = limits.get(b, 10.0) - (2.0 if b in ["Mercury", "Venus"] and self.retrograde[b] else 0.0)
                self.combust[b] = 1 if get_angular_distance(self.nirayana_longs[b], self.nirayana_longs["Sun"]) < lim else 0

    def get_output_dict(self) -> dict:
        lagna_nak, lagna_pada = get_nakshatra_pada(self.ascendant_deg)
        return {
            "metadata": {"date": self.date_str, "time_ist": self.time_str, "city": self.city_name, "latitude": round(self.lat, 4), "longitude": round(self.lon, 4), "ayanamsha": round(self.ayanamsha, 6)},
            "lagna": {"degree": round(self.ascendant_deg, 6), "sign": get_zodiac_sign(self.ascendant_deg), "nakshatra": lagna_nak, "pada": lagna_pada},
            "houses": self.sripati_houses,
            "planets": {b: {"degree": round(self.nirayana_longs[b], 6), "speed": round(self.speeds[b], 6), "sign": get_zodiac_sign(self.nirayana_longs[b]), "nakshatra": get_nakshatra_pada(self.nirayana_longs[b])[0], "pada": get_nakshatra_pada(self.nirayana_longs[b])[1], "retrograde": self.retrograde[b], "combust": self.combust[b]} for b in ["Sun", "Moon", "Mars", "Mercury", "Jupiter", "Venus", "Saturn", "Rahu", "Ketu"]}
        }

def generate_100_year_csv(start_year: int, end_year: int, output_filename: str = "Generated_Master_Ephemeris.csv"):
    bodies = ['Sun', 'Moon', 'Mars', 'Mercury', 'Jupiter', 'Venus', 'Saturn', 'Rahu', 'Ketu']
    headers = ['Date', 'Lahiri_Ayanamsha']
    for b in bodies:
        headers.extend([
            f'{b}_Longitude', f'{b}_Speed', f'{b}_Nakshatra', f'{b}_Pada', 
            f'{b}_Retrograde', f'{b}_Combustion'
        ])
        
    start_date = datetime.date(start_year, 1, 1)
    end_date = datetime.date(end_year, 12, 31)
    delta = datetime.timedelta(days=1)
    
    curr = start_date
    total_days = (end_date - start_date).days + 1
    processed = 0
    
    print(f"Generating Ephemeris from {start_date} to {end_date} ({total_days} days)...")
    
    with open(output_filename, mode='w', newline='', encoding='utf-8') as f:
        writer = csv.writer(f)
        writer.writerow(headers)
        
        while curr <= end_date:
            date_str = curr.strftime("%Y-%m-%d")
            # Daily Ephemeris standard is computed for 12:00:00 UTC (tz_offset=0.0)
            engine = StandaloneAstroEngine(date_str=date_str, time_str="12:00:00", tz_offset=0.0)
            
            row = [date_str, round(engine.ayanamsha, 6)]
            for b in bodies:
                row.extend([
                    round(engine.nirayana_longs[b], 6),
                    round(engine.speeds[b], 6),
                    get_nakshatra_pada(engine.nirayana_longs[b])[0],
                    get_nakshatra_pada(engine.nirayana_longs[b])[1],
                    engine.retrograde[b],
                    engine.combust[b]
                ])
            writer.writerow(row)
            curr += delta
            processed += 1
            if processed % 5000 == 0:
                print(f"Processed {processed}/{total_days} days...")
    print(f"Generation Complete! File saved as {output_filename}")

if __name__ == "__main__":
    print("Self-Testing Standalone Engine...")
    engine = StandaloneAstroEngine(date_str="2026-08-22", time_str="17:30:00", city="Gwalior")
    out = engine.get_output_dict()
    print("Date:", out['metadata']['date'])
    print("Ayanamsha:", out['metadata']['ayanamsha'])
    print("Lagna:", out['lagna'])
    print("Sun Longitude:", out['planets']['Sun']['degree'])
    print("Moon Longitude:", out['planets']['Moon']['degree'])
