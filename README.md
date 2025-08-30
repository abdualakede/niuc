#torvpn

#!/bin/bash
# سكربت لإخفاء الهوية (VPN + Tor) مع التشغيل والإيقاف

VPN_FILE="/home/username/myvpnfile.ovpn"   # ضع هنا ملف VPN الصحيح

start_anonymize() {
    echo "🔒 بدء تشغيل وضع التخفي..."

    # عرض الـ IP قبل أي تغيير
    echo "🌍 عنوان IP الحالي:"
    curl -s ifconfig.me

    # تحديث النظام
    sudo apt update && sudo apt upgrade -y

    # تشغيل VPN
    echo "🔄 الاتصال بـ VPN..."
    sudo openvpn --config "$VPN_FILE" --daemon
    sleep 10

    # عرض الـ IP بعد تشغيل VPN
    echo "🌍 عنوان IP بعد VPN:"
    curl -s ifconfig.me

    # تثبيت وتشغيل Tor
    echo "🌐 تثبيت وتشغيل Tor..."
    sudo apt install -y tor torbrowser-launcher torsocks
    torbrowser-launcher &

    sleep 15
    # عرض الـ IP عبر Tor
    echo "🌍 عنوان IP عبر Tor:"
    torsocks curl -s ifconfig.me

    echo "✅ تم تفعيل VPN + Tor وإخفاء الهوية."
}

stop_anonymize() {
    echo "🛑 إيقاف وضع التخفي..."

    # إيقاف VPN
    sudo killall openvpn

    # إيقاف Tor
    sudo killall tor
    sudo killall torbrowser-launcher

    echo "🌍 عنوان IP بعد الإيقاف:"
    curl -s ifconfig.me

    echo "✅ تم الرجوع للوضع الطبيعي."
}

case "$1" in
    start)
        start_anonymize
        ;;
    stop)
        stop_anonymize
        ;;
    *)
        echo "⚠️ الاستخدام: $0 {start|stop}"
        ;;
esac