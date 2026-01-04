# Django Blog Uygulaması

Bu proje, Django framework kullanılarak geliştirilmiş, makale paylaşımına ve yoruma olanak sağlayan basit bir blog uygulamasıdır.

## Özellikler

*   **Kullanıcı Yönetimi:** Kullanıcı kaydı, girişi ve çıkışı.
*   **Makale Yönetimi:** Kullanıcıların kendi makalelerini oluşturma, görüntüleme, güncelleme ve silme (CRUD) yeteneği.
*   **Zengin Metin Editörü:** CKEditor entegrasyonu sayesinde makale içeriğini zengin metin olarak düzenleme.
*   **Görsel Desteği:** Makalelere görsel ekleyebilme.
*   **Yorum Sistemi:** Kullanıcıların makalelere yorum yapabilmesi.
*   **Arama Fonksiyonu:** Makaleleri başlığa göre arama.
*   **Modern Arayüz:** Bootstrap 5 tabanlı responsive kullanıcı arayüzü.

## Kullanılan Teknolojiler

*   **Backend:** Python, Django
*   **Frontend:** HTML, CSS (Bootstrap 5), JavaScript
*   **Veritabanı:** SQLite (geliştirme ortamı için)
*   **Ek Kütüphaneler:**
    *   `django-crispy-forms` & `crispy-bootstrap5`: Formların Bootstrap 5 stilinde kolayca oluşturulması için.
    *   `django-ckeditor`: Zengin metin editörü entegrasyonu.
    *   `django-cleanup`: Model silindiğinde ilgili medya dosyalarını otomatik olarak temizler.
    *   `Pillow`: Görüntü işleme kütüphanesi.

## Kurulum ve Çalıştırma

Projeyi yerel ortamınızda çalıştırmak için aşağıdaki adımları izleyin:

1.  **Depoyu Klonlayın:**
    ```bash
    git clone https://github.com/KULLANICI_ADINIZ/PROJE_ADINIZ.git # Kendi depo URL'nizle değiştirin
    cd PROJE_ADINIZ
    ```

2.  **Sanal Ortam Oluşturun ve Aktive Edin:**
    ```bash
    python -m venv venv
    # Windows
    .\venv\Scripts\activate
    # macOS/Linux
    source venv/bin/activate
    ```

3.  **Bağımlılıkları Yükleyin:**
    ```bash
    pip install -r requirements.txt
    ```

4.  **Veritabanı Göçlerini Uygulayın:**
    ```bash
    python manage.py migrate
    ```

5.  **Süper Kullanıcı Oluşturun (İsteğe Bağlı):**
    Yönetici paneline erişmek için bir süper kullanıcı oluşturun.
    ```bash
    python manage.py createsuperuser
    ```

6.  **Geliştirme Sunucusunu Çalıştırın:**
    ```bash
    python manage.py runserver
    ```

    Uygulama `http://127.0.0.1:8000/` adresinde çalışacaktır.
    Yönetici paneline `http://127.0.0.1:8000/admin/` adresinden erişebilirsiniz.

## Kullanım

*   Uygulamayı çalıştırdıktan sonra tarayıcınızdan ana sayfaya erişebilirsiniz.
*   `/user/register/` adresinden yeni bir hesap oluşturabilirsiniz.
*   Oluşturduğunuz hesap ile giriş yaptıktan sonra `/articles/dashboard/` adresinden makale ekleyebilir, güncelleyebilir veya silebilirsiniz.
*   Herhangi bir makalenin detay sayfasına giderek yorum bırakabilirsiniz.

---
Afiyet olsun!
