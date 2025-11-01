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
          <el-form-item label="题目">
            <el-input
              v-model="formInline.keyword"
              placeholder="请输入题目关键词"
              class="search-input"
            ></el-input>
          </el-form-item>
          <el-form-item>
            <el-button type="primary" @click="onSearch" class="hover-button">查询</el-button>
          </el-form-item>
          <el-form-item>
            <el-button type="success" @click="dialogFormVisible = true" class="hover-button">添加题目</el-button>
          </el-form-item>
        </el-form>

        <!-- 数据表格 -->
        <el-table :data="tableData" style="width: 100%; margin-top: 20px" border>
          <el-table-column label="序号" width="80" align="center">
            <template slot-scope="scope">
              <span>{{ scope.row.id }}</span>
            </template>
          </el-table-column>
          <el-table-column label="问题" min-width="200">
            <template slot-scope="scope">
              <span>{{ scope.row.question }}</span>
            </template>
          </el-table-column>
          <el-table-column label="选项" min-width="250">
            <template slot-scope="scope">
              <div>A: {{ scope.row.optionA }}</div>
              <div>B: {{ scope.row.optionB }}</div>
              <div>C: {{ scope.row.optionC }}</div>
              <div>D: {{ scope.row.optionD }}</div>
            </template>
          </el-table-column>
          <el-table-column label="答案" width="80" align="center">
            <template slot-scope="scope">
              <el-tag>{{ scope.row.answer }}</el-tag>
            </template>
          </el-table-column>
          <el-table-column label="操作" width="180" align="center">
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

        <!-- 添加题目对话框 -->
        <el-dialog title="添加题目" :visible.sync="dialogFormVisible" width="40%">
          <el-form :model="form">
            <el-form-item label="题目" :label-width="formLabelWidth">
              <el-input v-model="form.question" type="textarea" :rows="3"></el-input>
            </el-form-item>
            <el-form-item label="选项A" :label-width="formLabelWidth">
              <el-input v-model="form.optionA"></el-input>
            </el-form-item>
            <el-form-item label="选项B" :label-width="formLabelWidth">
              <el-input v-model="form.optionB"></el-input>
            </el-form-item>
            <el-form-item label="选项C" :label-width="formLabelWidth">
              <el-input v-model="form.optionC"></el-input>
            </el-form-item>
            <el-form-item label="选项D" :label-width="formLabelWidth">
              <el-input v-model="form.optionD"></el-input>
            </el-form-item>
            <el-form-item label="答案" :label-width="formLabelWidth">
              <el-select v-model="form.answer" placeholder="请选择答案">
                <el-option label="A" value="A"></el-option>
                <el-option label="B" value="B"></el-option>
                <el-option label="C" value="C"></el-option>
                <el-option label="D" value="D"></el-option>
              </el-select>
            </el-form-item>
          </el-form>
          <div slot="footer" class="dialog-footer">
            <el-button @click="dialogFormVisible = false">取 消</el-button>
            <el-button type="primary" @click="onAddQuestion">确 定</el-button>
          </div>
        </el-dialog>
      </el-main>
    </el-container>
  </el-container>
</template>

<script>
export default {
  name: 'QuestionView',
  data() {
    return {
      activeMenu: '/question',
      formInline: {
        keyword: ''
      },
      dialogFormVisible: false,
      form: {
        question: '',
        optionA: '',
        optionB: '',
        optionC: '',
        optionD: '',
        answer: ''
      },
      formLabelWidth: '100px',
      currentPage: 1,
      pageSize: 5,
      total: 20,
      tableData: [
        {
          id: 1,
          question: 'Vue.js是什么?',
          optionA: '一个JavaScript框架',
          optionB: '一个CSS框架',
          optionC: '一个后端框架',
          optionD: '一个数据库',
          answer: 'A'
        },
        {
          id: 2,
          question: 'Element UI是用于什么的?',
          optionA: '后端开发',
          optionB: '前端UI组件库',
          optionC: '数据库管理',
          optionD: '服务器配置',
          answer: 'B'
        },
        {
          id: 3,
          question: 'JavaScript是什么类型的语言?',
          optionA: '编译型语言',
          optionB: '解释型语言',
          optionC: '标记语言',
          optionD: '样式语言',
          answer: 'B'
        },
        {
          id: 4,
          question: 'HTML的全称是什么?',
          optionA: 'Hyper Text Markup Language',
          optionB: 'High Tech Modern Language',
          optionC: 'Home Tool Markup Language',
          optionD: 'Hyperlinks and Text Markup Language',
          answer: 'A'
        },
        {
          id: 5,
          question: 'CSS用于做什么?',
          optionA: '网页布局和样式',
          optionB: '网页逻辑处理',
          optionC: '数据库查询',
          optionD: '服务器配置',
          answer: 'A'
        }
      ]
    }
  },
  methods: {
    onSearch() {
      console.log('搜索题目:', this.formInline.keyword)
    },
    handleEdit(index, row) {
      console.log('编辑题目:', index, row)
    },
    handleDelete(index, row) {
      console.log('删除题目:', index, row)
    },
    handlePageChange(page) {
      this.currentPage = page
      console.log('切换到第', page, '页')
    },
    onAddQuestion() {
      console.log('添加题目:', this.form)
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

