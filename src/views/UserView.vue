<template>
  <el-container style="height: 100vh">
    <!-- 侧边栏 -->
    <el-aside width="200px" style="background-color: #545c64">
      <div style="padding: 20px; text-align: center; color: white; font-size: 18px; font-weight: bold;">
        系统信息管理
      </div>
      <el-menu
        :default-active="activeMenu"
        class="el-menu-vertical"
        background-color="#545c64"
        text-color="#fff"
        active-text-color="#ffd04b"
        router
      >
        <el-menu-item index="/user">
          <i class="el-icon-user"></i>
          <span slot="title">用户管理</span>
        </el-menu-item>
        <el-menu-item index="/question">
          <i class="el-icon-document"></i>
          <span slot="title">题目管理</span>
        </el-menu-item>
      </el-menu>
    </el-aside>

    <!-- 主体内容 -->
    <el-container>
      <!-- 顶部标题 -->
      <el-header style="font-size: 32px; background-color: rgb(238, 241, 246); display: flex; align-items: center; justify-content: center;">
        Quiz后台管理
      </el-header>

      <!-- 主要内容区域 -->
      <el-main>
        <!-- 搜索栏 -->
        <el-form :inline="true" :model="formInline" class="search-form">
          <el-form-item label="用户名">
            <el-input
              v-model="formInline.keyword"
              placeholder="请输入用户名"
              class="search-input"
            ></el-input>
          </el-form-item>
          <el-form-item>
            <el-button type="primary" @click="onSearch" class="hover-button">查询用户</el-button>
          </el-form-item>
          <el-form-item>
            <el-button type="success" @click="dialogFormVisible = true" class="hover-button">添加用户</el-button>
          </el-form-item>
        </el-form>

        <!-- 数据表格 -->
        <el-table :data="tableData" style="width: 100%; margin-top: 20px" border>
          <el-table-column label="日期" width="180">
            <template slot-scope="scope">
              <i class="el-icon-time"></i>
              <span style="margin-left: 10px">{{ scope.row.date }}</span>
            </template>
          </el-table-column>
          <el-table-column label="用户名" width="180">
            <template slot-scope="scope">
              <span>{{ scope.row.name }}</span>
            </template>
          </el-table-column>
          <el-table-column label="密码">
            <template slot-scope="scope">
              <span>{{ scope.row.password }}</span>
            </template>
          </el-table-column>
          <el-table-column label="操作" width="180">
            <template slot-scope="scope">
              <el-button
                size="mini"
                @click="handleEdit(scope.$index, scope.row)"
                class="hover-button"
              >编辑</el-button>
              <el-button
                size="mini"
                type="danger"
                @click="handleDelete(scope.$index, scope.row)"
                class="hover-button"
              >删除</el-button>
            </template>
          </el-table-column>
        </el-table>

        <!-- 分页 -->
        <div style="margin-top: 20px; text-align: center;">
          <el-pagination
            background
            layout="prev, pager, next"
            :page-size="pageSize"
            :total="total"
            :current-page="currentPage"
            @current-change="handlePageChange"
          />
        </div>

        <!-- 添加用户对话框 -->
        <el-dialog title="添加用户" :visible.sync="dialogFormVisible" width="30%">
          <el-form :model="form">
            <el-form-item label="用户名" :label-width="formLabelWidth">
              <el-input v-model="form.username" autocomplete="off"></el-input>
            </el-form-item>
            <el-form-item label="密码" :label-width="formLabelWidth">
              <el-input v-model="form.password" type="password" autocomplete="off"></el-input>
            </el-form-item>
            <el-form-item label="确认密码" :label-width="formLabelWidth">
              <el-input v-model="form.confirmPassword" type="password" autocomplete="off"></el-input>
            </el-form-item>
          </el-form>
          <div slot="footer" class="dialog-footer">
            <el-button @click="dialogFormVisible = false">取 消</el-button>
            <el-button type="primary" @click="onAddUser">确 定</el-button>
          </div>
        </el-dialog>
      </el-main>
    </el-container>
  </el-container>
</template>

<script>
export default {
  name: 'UserView',
  data() {
    return {
      activeMenu: '/user',
      formInline: {
        keyword: ''
      },
      dialogFormVisible: false,
      form: {
        username: '',
        password: '',
        confirmPassword: ''
      },
      formLabelWidth: '100px',
      currentPage: 1,
      pageSize: 5,
      total: 20,
      tableData: [
        {
          date: '2016-05-02',
          name: '王小虎',
          password: '123456'
        },
        {
          date: '2016-05-04',
          name: '张小刚',
          password: '654321'
        },
        {
          date: '2016-05-01',
          name: '李小红',
          password: '111111'
        },
        {
          date: '2016-05-03',
          name: '赵小明',
          password: '222222'
        },
        {
          date: '2016-05-05',
          name: '陈小丽',
          password: '333333'
        }
      ]
    }
  },
  methods: {
    onSearch() {
      console.log('搜索用户:', this.formInline.keyword)
    },
    handleEdit(index, row) {
      console.log('编辑用户:', index, row)
    },
    handleDelete(index, row) {
      console.log('删除用户:', index, row)
    },
    handlePageChange(page) {
      this.currentPage = page
      console.log('切换到第', page, '页')
    },
    onAddUser() {
      console.log('添加用户:', this.form)
      this.dialogFormVisible = false
    }
  }
}
</script>

<style scoped>
.el-header {
  color: #333;
  line-height: 60px;
}

.el-aside {
  color: #333;
}

.search-form {
  margin-bottom: 20px;
}

.search-input {
  width: 200px;
}

/* Hover效果 */
.hover-button:hover {
  transform: translateY(-2px);
  box-shadow: 0 2px 12px 0 rgba(0, 0, 0, 0.3);
  transition: all 0.3s;
}

.el-table >>> .el-table__row:hover {
  background-color: #f5f7fa;
  cursor: pointer;
}
</style>

