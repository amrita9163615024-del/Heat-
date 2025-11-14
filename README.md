body {
        font-family: 'Arial', sans-serif;
            background: linear-gradient(to bottom, #ffb3ba, #ffdfba);
                color: #333;
                    text-align: center;
                        margin: 0;
                            padding: 20px;
                            }

                            .container {
                                max-width: 600px;
                                    margin: 0 auto;
                                        background: rgba(255, 255, 255, 0.8);
                                            border-radius: 15px;
                                                padding: 20px;
                                                    box-shadow: 0 4px 8px rgba(0,0,0,0.1);
                                                    }

                                                    h1 {
                                                        color: #ff69b4;
                                                            font-size: 2.5em;
                                                            }

                                                            #game-area {
                                                                position: relative;
                                                                    height: 400px;
                                                                        border: 2px dashed #ff69b4;
                                                                            border-radius: 10px;
                                                                                margin: 20px 0;
                                                                                    overflow: hidden;
                                                                                    }

                                                                                    .heart {
                                                                                        position: absolute;
                                                                                            font-size: 2em;
                                                                                                color: #ff1493;
                                                                                                    cursor: pointer;
                                                                                                        animation: float 3s infinite ease-in-out;
                                                                                                        }

                                                                                                        @keyframes float {
                                                                                                            0%, 100% { transform: translateY(0); }
                                                                                                                50% { transform: translateY(-20px); }
                                                                                                                }

                                                                                                                #score {
                                                                                                                    font-size: 1.5em;
                                                                                                                        margin-bottom: 10px;
                                                                                                                        }

                                                                                                                        #message {
                                                                                                                            font-size: 1.2em;
                                                                                                                                color: #ff69b4;
                                                                                                                                    margin-top: 20px;
                                                                                                                                    }

                                                                                                                                    .hidden {
                                                                                                                                        display: none;
                                                                                                                                        }

}