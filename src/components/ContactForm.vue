<template>
  <Form @submit="submitContact" :validation-schema="contactFormSchema">
    <div class="form-group">
      <label for="name">Tên</label>
      <Field
        name="name"
        type="text"
        class="form-control"
        v-model="contactLocal.name"
      />
      <ErrorMessage name="name" class="error-feedback" />
    </div>

    <div class="form-group">
      <label for="email">E-mail</label>
      <Field
        name="email"
        type="email"
        class="form-control"
        v-model="contactLocal.email"
      />
      <ErrorMessage name="email" class="error-feedback" />
    </div>

    <div class="form-group">
      <label for="address">Địa chỉ</label>
      <Field
        name="address"
        type="text"
        class="form-control"
        v-model="contactLocal.address"
      />
      <ErrorMessage name="address" class="error-feedback" />
    </div>

    <div class="form-group">
      <label for="phone">Điện thoại</label>
      <Field
        name="phone"
        type="tel"
        class="form-control"
        v-model="contactLocal.phone"
      />
      <ErrorMessage name="phone" class="error-feedback" />
    </div>

    <!-- Lựa chọn liên hệ yêu thích -->
    <div class="form-group form-check">
      <input
        id="favorite"
        type="checkbox"
        class="form-check-input"
        v-model="contactLocal.favorite"
        @change="toggleFavorite"
      />
      <label for="favorite" class="form-check-label">
        <strong>Liên hệ yêu thích</strong>
      </label>
    </div>

    <!-- Các nhóm sở thích chỉ hiện khi chọn yêu thích -->
    <div v-if="contactLocal.favorite" class="interest-box">
      <h5>Chọn sở thích:</h5>

      <div
        v-for="category in categories"
        :key="category.name"
        class="interest-group"
      >
        <div class="form-check">
          <input
            :id="category.name"
            type="checkbox"
            class="form-check-input"
            :value="category.name"
            v-model="contactLocal.interests"
            @change="toggleCategory(category)"
          />
          <label :for="category.name" class="form-check-label">
            <strong>{{ category.name }}</strong>
          </label>
        </div>

        <!-- Sở thích chi tiết hiện khi chọn nhóm -->
        <div
          v-if="contactLocal.interests.includes(category.name)"
          class="sub-interest"
        >
          <div v-for="item in category.items" :key="item" class="form-check">
            <input
              :id="item"
              type="checkbox"
              class="form-check-input"
              :value="item"
              v-model="contactLocal.interests"
            />
            <label :for="item" class="form-check-label">
              {{ item }}
            </label>
          </div>
        </div>
      </div>
    </div>

    <div class="form-group">
      <button type="submit" class="btn btn-primary">Lưu</button>

      <button
        v-if="contactLocal._id"
        type="button"
        class="ml-2 btn btn-danger"
        @click="deleteContact"
      >
        Xóa
      </button>

      <button type="button" class="ml-2 btn btn-danger" @click="Cancel">
        Thoát
      </button>
    </div>
  </Form>
</template>

<script>
import * as yup from "yup";
import { Form, Field, ErrorMessage } from "vee-validate";

export default {
  components: {
    Form,
    Field,
    ErrorMessage,
  },

  emits: ["submit:contact", "delete:contact"],

  props: {
    contact: {
      type: Object,
      required: true,
    },
  },

  data() {
    const contactFormSchema = yup.object().shape({
      name: yup
        .string()
        .required("Tên phải có giá trị.")
        .min(2, "Tên phải ít nhất 2 ký tự.")
        .max(50, "Tên có nhiều nhất 50 ký tự."),

      email: yup
        .string()
        .email("E-mail không đúng.")
        .max(50, "E-mail tối đa 50 ký tự."),

      address: yup.string().max(100, "Địa chỉ tối đa 100 ký tự."),

      phone: yup
        .string()
        .matches(/^(03|05|07|08|09)[0-9]{8}$/, "Số điện thoại không hợp lệ."),
    });

    return {
      contactLocal: {
        ...this.contact,
        favorite: this.contact.favorite ?? false,
        interests: [...(this.contact.interests || [])],
      },

      contactFormSchema,

      categories: [
        {
          name: "Thể thao",
          items: ["Bóng đá", "Bơi lội", "Cầu lông", "Bóng chuyền"],
        },
        {
          name: "Du lịch",
          items: [
            "Du lịch trong nước",
            "Du lịch nước ngoài",
            "Khám phá thiên nhiên",
          ],
        },
        {
          name: "Đọc sách",
          items: ["Sách văn học", "Sách khoa học", "Truyện tranh"],
        },
        {
          name: "Ẩm thực",
          items: ["Món Việt Nam", "Món nước ngoài", "Nấu ăn"],
        },
      ],
    };
  },

  methods: {
    submitContact() {
      this.$emit("submit:contact", this.contactLocal);
    },

    deleteContact() {
      this.$emit("delete:contact", this.contactLocal._id);
    },

    toggleFavorite() {
      if (!this.contactLocal.favorite) {
        this.contactLocal.interests = [];
      }
    },

    toggleCategory(category) {
      if (!this.contactLocal.interests.includes(category.name)) {
        this.contactLocal.interests = this.contactLocal.interests.filter(
          (item) => !category.items.includes(item),
        );
      }
    },

    Cancel() {
      const reply = window.confirm(
        "You have unsaved changes! Do you want to leave?",
      );

      if (!reply) {
        return false;
      } else {
        this.$router.push({ name: "contactbook" });
      }
    },
  },
};
</script>

<style scoped>
@import "@/assets/form.css";

.interest-box {
  margin: 15px 0;
  padding: 15px;
  border: 1px solid #ddd;
  border-radius: 6px;
  background: #f8f9fa;
}

.interest-box h5 {
  margin-bottom: 12px;
}

.interest-group {
  margin-bottom: 10px;
}

.sub-interest {
  margin: 8px 0 8px 28px;
  padding-left: 12px;
  border-left: 3px solid #b8d7f5;
}

.sub-interest .form-check {
  margin-bottom: 6px;
}
</style>
