<script>
import Header from './Header/Header.vue';
import { api } from '@/utils/api';

export default {
    components: {
        Header
    },
    data() {
        return {
            api,
            fileInfo: {
                name: '',
                size: 0
            },
            frequencies: [],
            entropy: null
        }
    },
    computed: {
        entropyClass() {
            if (this.entropy === null) return 'alert-secondary'
            if (this.entropy < 1) return 'alert-success'
            if (this.entropy < 4) return 'alert-warning'
            return 'alert-danger'
        }
    },
    methods: {
        handleFileUpload(event) {
            const file = event.target.files[0]
            if (!file) return

            this.fileInfo.name = file.name
            this.fileInfo.size = file.size

            const reader = new FileReader()
            reader.onload = (e) => {
                const arrayBuffer = e.target.result
                const byteArray = new Uint8Array(arrayBuffer)
                this.calculateEntropy(byteArray)
            }
            reader.readAsArrayBuffer(file)
        },

        calculateEntropy(byteArray) {
            const totalBytes = byteArray.length
            if (totalBytes === 0) {
                this.frequencies = []
                this.entropy = 0
                return
            }

            const frequencyMap = new Map()

            for (let i = 0; i < totalBytes; i++) {
                const byte = byteArray[i]
                frequencyMap.set(byte, (frequencyMap.get(byte) || 0) + 1)
            }

            this.frequencies = Array.from(frequencyMap.entries())
                .map(([charCode, count]) => {
                    const probability = count / totalBytes
                    let char = ''
                    if (charCode >= 32 && charCode <= 126) {
                        char = String.fromCharCode(charCode)
                    } else {
                        char = '□'
                    }

                    return {
                        char,
                        charCode,
                        count,
                        probability
                    }
                })
                .sort((a, b) => b.count - a.count)

            this.entropy = this.frequencies.reduce((sum, item) => {
                return sum - item.probability * Math.log2(item.probability)
            }, 0)
        },

        generateSameBytesFile() {
            const size = 10000
            const byteValue = 65
            const byteArray = new Uint8Array(size).fill(byteValue)
            this.downloadFile(byteArray, 'same_bytes.bin')
            this.calculateEntropy(byteArray)
            this.fileInfo.name = 'same_bytes.bin'
            this.fileInfo.size = size
        },

        generateRandomBinaryFile() {
            const size = 10000
            const byteArray = new Uint8Array(size)
            for (let i = 0; i < size; i++) {
                byteArray[i] = Math.random() < 0.5 ? 48 : 49
            }
            this.downloadFile(byteArray, 'random_binary.bin')
            this.calculateEntropy(byteArray)
            this.fileInfo.name = 'random_binary.bin'
            this.fileInfo.size = size
        },

        generateRandomBytesFile() {
            const size = 10000
            const byteArray = new Uint8Array(size)
            for (let i = 0; i < size; i++) {
                byteArray[i] = Math.floor(Math.random() * 256)
            }
            this.downloadFile(byteArray, 'random_bytes.bin')
            this.calculateEntropy(byteArray)
            this.fileInfo.name = 'random_bytes.bin'
            this.fileInfo.size = size
        },

        downloadFile(byteArray, filename) {
            const blob = new Blob([byteArray], { type: 'application/octet-stream' })
            const url = URL.createObjectURL(blob)
            const a = document.createElement('a')
            a.href = url
            a.download = filename
            document.body.appendChild(a)
            a.click()
            document.body.removeChild(a)
            URL.revokeObjectURL(url)
        }
    }
}
</script>

<template>
    <div class="container mt-5">
        <div class="row justify-content-center">
            <div class="col-md-10">
                <div class="card shadow">
                    <div class="card-header bg-primary text-white">
                        <h1 class="h4 mb-0">
                            <i class="fas fa-calculator me-2"></i>
                            Вычисление информационной энтропии файла
                        </h1>
                    </div>
                    <div class="card-body">
                        <div class="mb-4">
                            <label for="fileInput" class="form-label">Выберите файл для анализа:</label>
                            <input type="file" class="form-control" id="fileInput" @change="handleFileUpload"
                                ref="fileInput">
                        </div>

                        <div class="d-grid gap-2 d-md-flex justify-content-md-start mb-4">
                            <button class="btn btn-outline-primary me-md-2" @click="generateSameBytesFile">
                                <i class="fas fa-equals me-1"></i> Файл из одинаковых символов
                            </button>
                            <button class="btn btn-outline-secondary me-md-2" @click="generateRandomBinaryFile">
                                <i class="fas fa-random me-1"></i> Случайные 0 и 1
                            </button>
                            <button class="btn btn-outline-success" @click="generateRandomBytesFile">
                                <i class="fas fa-dice me-1"></i> Случайные байты (0-255)
                            </button>
                        </div>

                        <div v-if="fileInfo.name" class="alert alert-info">
                            <i class="fas fa-file me-2"></i>
                            <strong>Анализируемый файл:</strong> {{ fileInfo.name }} ({{ fileInfo.size }} байт)
                        </div>

                        <div v-if="entropy !== null" class="alert" :class="entropyClass">
                            <i class="fas fa-chart-bar me-2"></i>
                            <strong>Информационная энтропия:</strong> {{ entropy.toFixed(4) }} бит/символ
                        </div>

                        <div v-if="frequencies.length > 0" class="mt-4">
                            <h3 class="h5">Частоты символов:</h3>
                            <div class="table-responsive">
                                <table class="table table-striped table-hover">
                                    <thead>
                                        <tr>
                                            <th>Символ</th>
                                            <th>Код</th>
                                            <th>Частота</th>
                                            <th>Вероятность</th>
                                        </tr>
                                    </thead>
                                    <tbody>
                                        <tr v-for="item in frequencies" :key="item.charCode">
                                            <td>{{ item.char }}</td>
                                            <td>{{ item.charCode }}</td>
                                            <td>{{ item.count }}</td>
                                            <td>{{ item.probability.toFixed(6) }}</td>
                                        </tr>
                                    </tbody>
                                </table>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>

</template>

<style>
.card {
    border: none;
    border-radius: 10px;
}

.table th {
    border-top: none;
}
</style>