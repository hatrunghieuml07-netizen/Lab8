<template>
  <div class="container mt-5">
    <h1 class="text-primary mb-4">
      So sánh Nuxt.js và Vue.js
    </h1>

    <table class="table table-bordered table-striped">
      <thead class="table-primary">
        <tr>
          <th>Tiêu chí</th>
          <th>Nuxt.js</th>
          <th>Vue.js</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td>Rendering</td>
          <td>SSR (Server-Side Rendering)</td>
          <td>CSR (Client-Side Rendering)</td>
        </tr>
        <tr>
          <td>Routing</td>
          <td>Tự động thông qua Pages</td>
          <td>Cần cấu hình thủ công</td>
        </tr>
        <tr>
          <td>Quản lý trạng thái</td>
          <td>Tích hợp dễ dàng với Vuex</td>
          <td>Cần cấu hình thêm</td>
        </tr>
      </tbody>
    </table>

    <div class="mt-4">
      <NuxtLink to="/" class="btn btn-secondary me-2">
        Trở về trang chính
      </NuxtLink>

      <NuxtLink to="/benefits" class="btn btn-success">
        Lợi ích của Nuxt.js
      </NuxtLink>
    </div>
  </div>
</template>
