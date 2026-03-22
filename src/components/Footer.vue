<template>
    <footer class="footer">
        <div class="container">
            <div class="row">
                <div class="col-md-4 mb-4">
                    <h4 class="footer-heading">HomeStay</h4>
                    <ul class="list-unstyled">
                        <li><a href="#" class="footer-link">О нас</a></li>
                        <li><a href="#" class="footer-link">Как это работает</a></li>
                        <li><a href="#" class="footer-link">FAQ</a></li>
                        <li><a href="#" class="footer-link">Блог</a></li>
                    </ul>
                </div>
                <div class="col-md-4 mb-4">
                    <h4 class="footer-heading">Для партнеров</h4>
                    <ul class="list-unstyled">
                        <li><a href="#" class="footer-link">Стать хозяином</a></li>
                        <li><a href="#" class="footer-link">Правила размещения</a></li>
                        <li><a href="#" class="footer-link">Программа лояльности</a></li>
                        <li><a href="#" class="footer-link">Поддержка</a></li>
                    </ul>
                </div>
                <div class="col-md-4 mb-4">
                    <h4 class="footer-heading">Контакты</h4>
                    <ul class="list-unstyled">
                        <li><i class="bi bi-telephone"></i> 8 (800) 123-45-67</li>
                        <li><i class="bi bi-envelope"></i> support@homestay.ru</li>
                        <li><i class="bi bi-geo-alt"></i> Москва, ул. Тверская, 1</li>
                    </ul>
                    <div class="social-icons mt-3">
                        <a href="#" class="me-2"><i class="bi bi-telegram"></i></a>
                        <a href="#" class="me-2"><i class="bi bi-vk"></i></a>
                        <a href="#" class="me-2"><i class="bi bi-instagram"></i></a>
                        <a href="#"><i class="bi bi-youtube"></i></a>
                    </div>
                </div>
            </div>
            <div class="text-center mt-4 pt-3 border-top border-secondary">
                <p class="mb-0">© 2026 HomeStay. Все права защищены.</p>
            </div>
        </div>
    </footer>
</template>

<style scoped>
.footer {
    background: #e8ddd0 !important;
    padding: 60px 0 30px;
    border-radius: 40px 40px 0 0;
    margin-top: 80px;
}
.footer-heading {
    font-family: 'Playfair Display', serif;
    font-size: 1.2rem;
    margin-bottom: 1rem;
    color: #2c2c2c;
}
.footer-link {
    color: #3a3a3a;
    text-decoration: none;
}
.footer-link:hover {
    color: #b8a89a;
    text-decoration: underline;
}
.social-icons a {
    color: #2c2c2c;
    font-size: 1.5rem;
    transition: color 0.2s;
}
.social-icons a:hover {
    color: #b8a89a;
}
.list-unstyled li {
    margin-bottom: 8px;
}
</style>