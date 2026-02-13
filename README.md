# Valentine-with-him
index.html
<!DOCTYPE html>
<html>
<head>
<title>Ultimate Proposal ❤️</title>

<style>
body {
  margin: 0;
  padding: 0;
  font-family: 'Comic Sans MS', cursive;
  text-align: center;
  background: linear-gradient(135deg, #ff758c, #ff7eb3);
  color: white;
  overflow-x: hidden;
  transition: 1s;
}

h1 {
  margin-top: 40px;
  font-size: 40px;
  animation: float 3s ease-in-out infinite;
}

.section { padding: 30px; }

button {
  padding: 15px 25px;
  font-size: 18px;
  border: none;
  border-radius: 30px;
  cursor: pointer;
  margin: 10px;
}

#yesBtn { background: white; color: #ff4e7a; }
#yesBtn:hover { background:#ff4e7a; color:white; }

#noBtn {
  background:#ffd6d6;
  color:#ff4e7a;
  position:absolute;
}

@keyframes float {
  0%{transform:translateY(0);}
  50%{transform:translateY(-10px);}
  100%{transform:translateY(0);}
}

/* Shake */
@keyframes shake {
  0%{transform:translate(0);}
  25%{transform:translate(-8px,8px);}
  50%{transform:translate(8px,-8px);}
  75%{transform:translat
